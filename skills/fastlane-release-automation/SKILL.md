---
name: fastlane-release-automation
description: Build, sign and upload iOS (TestFlight / App Store Connect), Mac and Android (Play internal track) builds with fastlane and API keys, safely. Use when setting up or fixing release lanes, bumping build numbers, exporting an IPA/AAB, uploading to TestFlight or Play, or when an export or upload fails. Keeps every secret out of the repo.
---

# fastlane release automation

A small, safe lane set that we reuse across apps. Default behaviour is **upload without submitting for review**. Submission, release and pricing stay a manual, owner-approved step.

## Principles
1. **Secrets never live in the repo.** Keep IDs and key paths in one file outside every repo, for example `~/.config/fastlane/accounts.env` (mode 600), with variables only:
   ```
   ASC_KEY_ID=...            # App Store Connect API key id
   ASC_ISSUER_ID=...         # issuer id
   ASC_KEY_PATH=~/.private/AuthKey_XXXX.p8   # path only; the .p8 stays on disk, outside git
   PLAY_JSON_KEY_PATH=~/.private/play-service-account.json
   ```
   Never print these values, never commit them, never paste a key's contents into chat or notes. Add `*.p8`, `*.jks`, `*.keystore`, `*.mobileprovision`, `*.p12`, `keystore.properties`, `google-services.json` where appropriate, `accounts.env` and `fastlane/report.xml` to `.gitignore`.
2. **Upload lanes never submit by default.** Offer `submit:true` as an explicit option and only run it on the owner's go-ahead.
3. **Build number = latest in App Store Connect + 1**, fetched by the lane. Do not hand-edit the project for it; pass it as `CURRENT_PROJECT_VERSION` on the command line, then commit the number you shipped.
4. **One lane per job:** `test`, `build` (no upload), `beta` (TestFlight internal only), `release` (binary to App Store Connect, no review).
5. **Run the repo's own tests first** inside `beta` and `release`.

## iOS Fastfile skeleton (generic)

```ruby
default_platform(:ios)

# Load IDs/paths (not secrets' contents) from a file outside the repo
ACCOUNTS_ENV = File.expand_path("~/.config/fastlane/accounts.env")
if File.exist?(ACCOUNTS_ENV)
  File.readlines(ACCOUNTS_ENV).each do |line|
    next if line.strip.empty? || line.strip.start_with?("#")
    key, value = line.strip.split("=", 2)
    ENV[key] ||= value.to_s.gsub(/\A["']|["']\z/, "")
  end
end

def asc_key
  path = File.expand_path(ENV["ASC_KEY_PATH"].to_s)
  UI.user_error!("Set ASC_KEY_ID, ASC_ISSUER_ID, ASC_KEY_PATH") unless ENV["ASC_KEY_ID"] && ENV["ASC_ISSUER_ID"] && File.file?(path)
  app_store_connect_api_key(key_id: ENV["ASC_KEY_ID"], issuer_id: ENV["ASC_ISSUER_ID"], key_filepath: path)
end

def next_build(app_id, platform)
  latest_testflight_build_number(app_identifier: app_id, platform: platform, initial_build_number: 0).to_i + 1
end

def xcode_auth_args
  p = File.expand_path(ENV["ASC_KEY_PATH"].to_s)
  "-allowProvisioningUpdates -authenticationKeyPath '#{p}' -authenticationKeyID #{ENV['ASC_KEY_ID']} -authenticationKeyIssuerID #{ENV['ASC_ISSUER_ID']}"
end

platform :ios do
  lane :build do |options|
    asc_key
    num = options[:build] || next_build("com.example.app", "ios")
    build_app(scheme: "App", configuration: "Release", export_method: "app-store",
              output_directory: "build/fastlane", output_name: "App-#{num}.ipa",
              xcargs: "CURRENT_PROJECT_VERSION=#{num} #{xcode_auth_args}",
              export_xcargs: xcode_auth_args, clean: true)
  end

  lane :beta do |options|
    build(options)
    upload_to_testflight(skip_waiting_for_build_processing: true, distribute_external: false)
  end

  lane :release do |options|
    build(options)
    upload_to_app_store(app_identifier: "com.example.app", force: true,
                        skip_metadata: true, skip_screenshots: true,
                        submit_for_review: options[:submit] == true,   # default: do NOT submit
                        automatic_release: false)
  end
end
```

Use `-allowProvisioningUpdates` with the API key so Xcode creates or refreshes the App Store profile; that fixes the common "no iOS App Store provisioning profile" export failure without hand-made profiles.

## Android lanes (generic)
- Build the signed bundle with Gradle (`bundleRelease`); signing reads a git-ignored `keystore.properties` (store path, alias and passwords stay local).
- Upload with `upload_to_play_store(track: "internal", release_status: "draft", aab: path, json_key: ENV["PLAY_JSON_KEY_PATH"])`. **Draft** on the internal track is the safe default; promoting to closed or production is manual and owner-approved.
- The very first upload of a brand-new app is usually done by hand in the console (the API refuses until the app exists and has had a first release).
- Keep `mapping.txt` for every release that was minified, and test the **release** build on a real device before uploading.

## Common failures and fixes
| Symptom | Cause | Fix |
|---|---|---|
| "No profiles for 'bundle id' found" / export fails | No App Store provisioning profile | Run with `-allowProvisioningUpdates` + API key args, or create the profile in the developer portal |
| Upload rejected: build number already used | Reused or guessed a number | Let the lane fetch latest + 1; a failed-processing build still burns its number |
| Missing Compliance warning on build | Encryption question unanswered | Set `ITSAppUsesNonExemptEncryption` in Info.plist (true only if you use non-exempt crypto) |
| Build uploaded but not selectable | Still processing | Wait for processed state; do not report "ready" before that |
| Keychain shows zero signing identities in a sandboxed shell | Sandbox hides the login keychain | Re-run the identity check outside the sandbox before declaring credentials missing |
| Play upload API says app not found | No first release yet | Create the app and first draft release in the console |
| Release build crashes, debug works | R8/ProGuard stripped classes (database, workers) | Add keep rules, test the release build on a device |

## Safety rules for the agent
- Do not run `release` with `submit:true`, change prices, or touch agreements without the owner's explicit yes in the current chat.
- Do not read private key files; pass their **paths** to the tools only.
- Record in your handoff: repo, branch, commit hash, build number, artifact path and its SHA-256, and whether it was uploaded (yes/no).
