# အခန်း (၃၆): CI/CD

## CI/CD ဆိုတာ

- **CI** (Continuous Integration) - Code change တိုင်းကို auto build & test
- **CD** (Continuous Deployment) - Auto release

---

## GitHub Actions

### Basic Workflow
```yaml
# .github/workflows/android.yml
name: Android CI

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'

      - name: Grant execute permission for gradlew
        run: chmod +x gradlew

      - name: Build
        run: ./gradlew build

      - name: Run Tests
        run: ./gradlew test
```

---

## Full CI Pipeline

```yaml
name: Android CI/CD

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'
          cache: gradle

      - name: Run Lint
        run: ./gradlew lint

      - name: Run Unit Tests
        run: ./gradlew test

      - name: Upload Test Results
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: test-results
          path: app/build/reports/tests/

  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'
          cache: gradle

      - name: Build Debug APK
        run: ./gradlew assembleDebug

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: debug-apk
          path: app/build/outputs/apk/debug/

  release:
    needs: build
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'
          cache: gradle

      - name: Decode Keystore
        run: echo "${{ secrets.KEYSTORE_BASE64 }}" | base64 -d > app/keystore.jks

      - name: Build Release AAB
        run: ./gradlew bundleRelease
        env:
          KEYSTORE_PASSWORD: ${{ secrets.KEYSTORE_PASSWORD }}
          KEY_ALIAS: ${{ secrets.KEY_ALIAS }}
          KEY_PASSWORD: ${{ secrets.KEY_PASSWORD }}

      - name: Upload AAB
        uses: actions/upload-artifact@v4
        with:
          release-aab
          app/build/outputs/bundle/release/
```

---

## Secrets သတ်မှတ်ခြင်း

GitHub repo Settings → Secrets → Actions:

| Secret | ဖော်ပြချက် |
|---|---|
| `KEYSTORE_BASE64` | Base64 encoded keystore |
| `KEYSTORE_PASSWORD` | Keystore password |
| `KEY_ALIAS` | Key alias |
| `KEY_PASSWORD` | Key password |
| `PLAY_STORE_JSON` | Play Store service account |

### Keystore Encode
```bash
base64 -i keystore.jks | tr -d '\n'
```

---

## Fastlane

### Install
```bash
gem install fastlane
```

### Fastfile
```ruby
# fastlane/Fastfile
default_platform(:android)

platform :android do
  desc "Run tests"
  lane :test do
    gradle(task: "test")
  end

  desc "Build debug"
  lane :build_debug do
    gradle(task: "assembleDebug")
  end

  desc "Deploy to Play Store"
  lane :deploy do
    gradle(task: "bundleRelease")
    upload_to_play_store(
      track: "internal",
      aab: "app/build/outputs/bundle/release/app-release.aab"
    )
  end
end
```

### GitHub Actions + Fastlane
```yaml
- name: Deploy with Fastlane
  run: bundle exec fastlane deploy
  env:
    PLAY_STORE_JSON: ${{ secrets.PLAY_STORE_JSON }}
```

---

## Dependency Updates

### Dependabot
```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: "gradle"
    directory: "/"
    schedule:
      interval: "weekly"
    open-pull-requests-limit: 10
```

### Renovate
```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["config:base"]
}
```

---

## Code Quality

###ktlint
```yaml
- name: ktlint
  run: ./gradlew ktlintCheck
```

### Detekt
```yaml
- name: Detekt
  run: ./gradlew detekt
```

---

## Cache Strategy

```yaml
- name: Cache Gradle
  uses: actions/cache@v4
  with:
    path: |
      ~/.gradle/caches
      ~/.gradle/wrapper
    key: ${{ runner.os }}-gradle-${{ hashFiles('**/*.gradle*') }}
    restore-keys: |
      ${{ runner.os }}-gradle-
```

---

## CI/CD Checklist

- [ ] GitHub Actions workflow setup
- [ ] Lint check
- [ ] Unit tests
- [ ] Build debug APK
- [ ] Build release AAB
- [ ] Signing configured with secrets
- [ ] Play Store deployment
- [ ] Dependabot for updates
- [ ] Code quality tools

---

## 🎉 ဂုဏ်ယူပါတယ်! သင်ခန်းစာ အားလုံး ပြီးဆုံးပါပြီ!

➡️ [ပြန်ကြည့်ရန်: README](../README.md)
