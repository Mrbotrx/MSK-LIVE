### File: `.github/workflows/msk-live.yml`
> **বাংলা ব্যাখ্যা:** এটিই প্রজেক্টের **একমাত্র** GitHub Actions ফাইল। সাধারণ `git push` করলে এটি শুধু Android APK, Windows Portable (`MSK-LIVE.exe`) এবং Windows Installer (`MSK-LIVE-Setup.exe`) বিল্ড ও টেস্ট করে Artifact হিসেবে জমা রাখবে—অটোমেটিক Release প্রকাশ করবে না। আপনি যখন GitHub Actions ট্যাবে গিয়ে **"Run workflow"** বাটনে ক্লিক করে `RELEASE = true` এবং `RELEASE_TAG = v1.0.0` দেবেন, কেবল তখনই সব ফাইল যাচাই করে GitHub Release তৈরি হবে।

```yaml
name: MSK LIVE CI-CD

on:
  push:
    branches:
      - main
  workflow_dispatch:
    inputs:
      BUILD_TARGET:
        description: "Select platform build target"
        required: true
        default: "both"
        type: choice
        options:
          - both
          - android
          - windows
      RELEASE:
        description: "Publish GitHub Release (manual request only)"
        required: true
        default: false
        type: boolean
      RELEASE_TAG:
        description: "Release tag (required when RELEASE=true, e.g. v1.0.0)"
        required: false
        default: ""
        type: string

concurrency:
  group: msk-live-${{ github.ref }}-${{ github.event_name }}
  cancel-in-progress: false

permissions:
  contents: read

jobs:
  validate-inputs:
    name: Validate Workflow Inputs
    runs-on: ubuntu-latest
    outputs:
      build_android: ${{ steps.resolve.outputs.build_android }}
      build_windows: ${{ steps.resolve.outputs.build_windows }}
      do_release: ${{ steps.resolve.outputs.do_release }}
      release_tag: ${{ steps.resolve.outputs.release_tag }}
    steps:
      - name: Resolve Targets and Release Policy
        id: resolve
        shell: bash
        run: |
          TARGET="${{ inputs.BUILD_TARGET || 'both' }}"
          BUILD_ANDROID="false"
          BUILD_WINDOWS="false"
          if [[ "$TARGET" == "both" || "$TARGET" == "android" ]]; then
            BUILD_ANDROID="true"
          fi
          if [[ "$TARGET" == "both" || "$TARGET" == "windows" ]]; then
            BUILD_WINDOWS="true"
          fi

          DO_RELEASE="false"
          TAG="${{ inputs.RELEASE_TAG }}"
          if [[ "${{ github.event_name }}" == "workflow_dispatch" && "${{ inputs.RELEASE }}" == "true" ]]; then
            if [[ -z "$TAG" ]]; then
              echo "::error::RELEASE=true requires a valid non-empty RELEASE_TAG."
              exit 1
            fi
            if [[ ! "$TAG" =~ ^v[0-9]+\.[0-9]+\.[0-9]+([-.][A-Za-z0-9.]+)?$ ]]; then
              echo "::error::RELEASE_TAG must follow semantic tag format such as v1.0.0"
              exit 1
            fi
            if [[ "$TARGET" != "both" ]]; then
              echo "::error::Release requires BUILD_TARGET=both so APK, Portable EXE, and Setup EXE are all verified."
              exit 1
            fi
            DO_RELEASE="true"
          fi

          echo "build_android=$BUILD_ANDROID" >> "$GITHUB_OUTPUT"
          echo "build_windows=$BUILD_WINDOWS" >> "$GITHUB_OUTPUT"
          echo "do_release=$DO_RELEASE" >> "$GITHUB_OUTPUT"
          echo "release_tag=$TAG" >> "$GITHUB_OUTPUT"

  android-build:
    name: Android Build & Test (MSK-LIVE.apk)
    needs: validate-inputs
    if: needs.validate-inputs.outputs.build_android == 'true'
    runs-on: ubuntu-latest
    outputs:
      signing_status: ${{ steps.sign-check.outputs.signing_status }}
    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "17"

      - name: Setup Gradle & Cache
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: "8.10.2"

      - name: Check Android Signing Secrets Availability
        id: sign-check
        shell: bash
        env:
          HAS_KEYSTORE: ${{ secrets.KEYSTORE_BASE64 != '' }}
          HAS_STORE_PASS: ${{ secrets.STORE_PASSWORD != '' }}
          HAS_ALIAS: ${{ secrets.KEY_ALIAS != '' }}
          HAS_KEY_PASS: ${{ secrets.KEY_PASSWORD != '' }}
        run: |
          if [[ "$HAS_KEYSTORE" == "true" && "$HAS_STORE_PASS" == "true" && "$HAS_ALIAS" == "true" && "$HAS_KEY_PASS" == "true" ]]; then
            echo "signing_status=signed-release" >> "$GITHUB_OUTPUT"
          else
            echo "signing_status=unsigned-debug" >> "$GITHUB_OUTPUT"
          fi

      - name: Prepare Gradle Wrapper Permissions
        shell: bash
        run: |
          cd android
          if [[ -f "./gradlew" ]]; then
            chmod +x ./gradlew
          fi

      - name: Run Android Unit Tests & Lint
        shell: bash
        run: |
          cd android
          if [[ -f "./gradlew" && -f "./gradle/wrapper/gradle-wrapper.jar" ]]; then
            ./gradlew clean test lint --no-daemon
          else
            gradle clean test lint --no-daemon
          fi

      - name: Build Android APK
        shell: bash
        env:
          SIGNING_STATUS: ${{ steps.sign-check.outputs.signing_status }}
          KEYSTORE_BASE64: ${{ secrets.KEYSTORE_BASE64 }}
          STORE_PASSWORD: ${{ secrets.STORE_PASSWORD }}
          KEY_ALIAS: ${{ secrets.KEY_ALIAS }}
          KEY_PASSWORD: ${{ secrets.KEY_PASSWORD }}
        run: |
          cd android
          mkdir -p ../dist/android
          if [[ "$SIGNING_STATUS" == "signed-release" ]]; then
            echo "$KEYSTORE_BASE64" | base64 --decode > app/release.keystore
            if [[ -f "./gradlew" && -f "./gradle/wrapper/gradle-wrapper.jar" ]]; then
              ./gradlew assembleRelease --no-daemon \
                -Pandroid.injected.signing.store.file="$(pwd)/app/release.keystore" \
                -Pandroid.injected.signing.store.password="$STORE_PASSWORD" \
                -Pandroid.injected.signing.key.alias="$KEY_ALIAS" \
                -Pandroid.injected.signing.key.password="$KEY_PASSWORD"
            else
              gradle assembleRelease --no-daemon \
                -Pandroid.injected.signing.store.file="$(pwd)/app/release.keystore" \
                -Pandroid.injected.signing.store.password="$STORE_PASSWORD" \
                -Pandroid.injected.signing.key.alias="$KEY_ALIAS" \
                -Pandroid.injected.signing.key.password="$KEY_PASSWORD"
            fi
            rm -f app/release.keystore
            APK_SRC="app/build/outputs/apk/release/app-release.apk"
          else
            echo "::notice::Signing secrets not configured. Building debug/unsigned APK."
            if [[ -f "./gradlew" && -f "./gradle/wrapper/gradle-wrapper.jar" ]]; then
              ./gradlew assembleDebug --no-daemon
            else
              gradle assembleDebug --no-daemon
            fi
            APK_SRC="app/build/outputs/apk/debug/app-debug.apk"
          fi

          if [[ ! -f "$APK_SRC" ]]; then
            echo "::error::Expected APK not produced at $APK_SRC"
            exit 1
          fi
          cp "$APK_SRC" ../dist/android/MSK-LIVE.apk
          echo "Build type: $SIGNING_STATUS" > ../dist/android/BUILD_INFO.txt

      - name: Upload Android APK Artifact
        uses: actions/upload-artifact@v4
        with:
          name: MSK-LIVE-ANDROID
          path: dist/android/MSK-LIVE.apk
          if-no-files-found: error

  windows-build:
    name: Windows Build, Test & Installer (EXE + Setup)
    needs: validate-inputs
    if: needs.validate-inputs.outputs.build_windows == 'true'
    runs-on: windows-latest
    outputs:
      win_signing_status: ${{ steps.win-sign.outputs.win_signing_status }}
    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Setup .NET 8 SDK
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: "8.0.x"

      - name: Restore, Build Release & Run Unit Tests
        shell: pwsh
        run: |
          dotnet restore windows/MSKLive.sln
          dotnet build windows/MSKLive.sln -c Release --no-restore
          dotnet test windows/MSKLive.sln -c Release --no-build --verbosity normal

      - name: Publish Self-Contained win-x64 Portable EXE
        shell: pwsh
        run: |
          New-Item -ItemType Directory -Force -Path "dist/windows/portable" | Out-Null
          New-Item -ItemType Directory -Force -Path "dist/windows/installer" | Out-Null
          dotnet publish windows/MSKLive.App/MSKLive.App.csproj `
            -c Release `
            -r win-x64 `
            --self-contained true `
            -p:PublishSingleFile=true `
            -p:IncludeNativeLibrariesForSelfExtract=true `
            -o windows/publish/win-x64

          $publishedExe = "windows/publish/win-x64/MSKLive.App.exe"
          if (-not (Test-Path $publishedExe)) {
            $publishedExe = "windows/publish/win-x64/MSK-LIVE.exe"
          }
          if (-not (Test-Path $publishedExe)) {
            Write-Error "Published executable not found in windows/publish/win-x64"
            exit 1
          }
          Copy-Item $publishedExe "dist/windows/portable/MSK-LIVE.exe" -Force

      - name: Build Windows Installer via Inno Setup
        shell: pwsh
        run: |
          $iscc = "C:\Program Files (x86)\Inno Setup 6\ISCC.exe"
          if (-not (Test-Path $iscc)) {
            choco install innosetup -y
          }
          if (-not (Test-Path $iscc)) {
            Write-Error "Inno Setup compiler (ISCC.exe) not found."
            exit 1
          }
          & $iscc "/Odist\windows\installer" "windows\installer\MSKLive.iss"
          if ($LASTEXITCODE -ne 0) {
            exit $LASTEXITCODE
          }
          if (-not (Test-Path "dist/windows/installer/MSK-LIVE-Setup.exe")) {
            Write-Error "MSK-LIVE-Setup.exe was not generated."
            exit 1
          }

      - name: Optional Windows Authenticode Signing & Verification
        id: win-sign
        shell: pwsh
        env:
          CERT_B64: ${{ secrets.WINDOWS_CERTIFICATE }}
          CERT_PASS: ${{ secrets.WINDOWS_CERTIFICATE_PASSWORD }}
        run: |
          if ([string]::IsNullOrWhiteSpace($env:CERT_B64) -or [string]::IsNullOrWhiteSpace($env:CERT_PASS)) {
            Write-Host "Windows signing certificate not configured. Keeping unsigned executables."
            "win_signing_status=unsigned" | Out-File -FilePath $env:GITHUB_OUTPUT -Append -Encoding utf8
            exit 0
          }

          $pfxPath = "$env:RUNNER_TEMP\msk_win_cert.pfx"
          [IO.File]::WriteAllBytes($pfxPath, [Convert]::FromBase64String($env:CERT_B64))
          $signtool = Get-ChildItem "C:\Program Files (x86)\Windows Kits\10\bin\*\x64\signtool.exe" | Select-Object -Last 1 -ExpandProperty FullName
          if (-not $signtool) {
            Remove-Item $pfxPath -Force -ErrorAction SilentlyContinue
            Write-Error "signtool.exe not found on runner."
            exit 1
          }

          foreach ($exe in @("dist/windows/portable/MSK-LIVE.exe", "dist/windows/installer/MSK-LIVE-Setup.exe")) {
            & $signtool sign /f $pfxPath /p $env:CERT_PASS /fd SHA256 /tr http://timestamp.digicert.com /td SHA256 $exe
            if ($LASTEXITCODE -ne 0) { Remove-Item $pfxPath -Force; exit $LASTEXITCODE }
            & $signtool verify /pa $exe
            if ($LASTEXITCODE -ne 0) { Remove-Item $pfxPath -Force; exit $LASTEXITCODE }
          }
          Remove-Item $pfxPath -Force -ErrorAction SilentlyContinue
          "win_signing_status=signed-verified" | Out-File -FilePath $env:GITHUB_OUTPUT -Append -Encoding utf8

      - name: Upload Windows Portable Artifact
        uses: actions/upload-artifact@v4
        with:
          name: MSK-LIVE-WINDOWS-PORTABLE
          path: dist/windows/portable/MSK-LIVE.exe
          if-no-files-found: error

      - name: Upload Windows Installer Artifact
        uses: actions/upload-artifact@v4
        with:
          name: MSK-LIVE-WINDOWS-INSTALLER
          path: dist/windows/installer/MSK-LIVE-Setup.exe
          if-no-files-found: error

  manual-release:
    name: Publish Manual GitHub Release
    needs: [validate-inputs, android-build, windows-build]
    if: ${{ needs.validate-inputs.outputs.do_release == 'true' && success() }}
    runs-on: ubuntu-latest
    permissions:
      contents: write
    steps:
      - name: Download All Verified Build Artifacts
        uses: actions/download-artifact@v4
        with:
          path: release-assets

      - name: Verify All Three Release Binaries Exist
        shell: bash
        run: |
          mkdir -p final-release
          cp release-assets/MSK-LIVE-ANDROID/MSK-LIVE.apk final-release/MSK-LIVE.apk
          cp release-assets/MSK-LIVE-WINDOWS-PORTABLE/MSK-LIVE.exe final-release/MSK-LIVE.exe
          cp release-assets/MSK-LIVE-WINDOWS-INSTALLER/MSK-LIVE-Setup.exe final-release/MSK-LIVE-Setup.exe

          for f in MSK-LIVE.apk MSK-LIVE.exe MSK-LIVE-Setup.exe; do
            if [[ ! -s "final-release/$f" ]]; then
              echo "::error::Missing or empty release binary: $f"
              exit 1
            fi
          done
          ls -lh final-release/

      - name: Create GitHub Release
        uses: softprops/action-gh-release@v2
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        with:
          tag_name: ${{ needs.validate-inputs.outputs.release_tag }}
          name: "MSK LIVE ${{ needs.validate-inputs.outputs.release_tag }}"
          generate_release_notes: true
          fail_on_unmatched_files: true
          body: |
            ### MSK LIVE — Official Build Release
            - **Android Status:** ${{ needs.android-build.outputs.signing_status }} (`MSK-LIVE.apk`)
            - **Windows Status:** ${{ needs.windows-build.outputs.win_signing_status }} (`MSK-LIVE.exe`, `MSK-LIVE-Setup.exe`)
          files: |
            final-release/MSK-LIVE.apk
            final-release/MSK-LIVE.exe
            final-release/MSK-LIVE-Setup.exe
