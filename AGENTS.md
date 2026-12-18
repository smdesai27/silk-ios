# Silk: an iOS Screen Time app

Distracting apps live behind one door; you ask in plain words, spend from one daily budget, and
the door locks behind you. `README.md` describes the product, the five rules the code enforces,
the architecture and the tests.

This repository is public. Keep this file free of anything private.

gbrain-entities: projects/silk

## Where context lives

- `README.md`: rules, architecture and tests. Read "The rules the code enforces" before changing
  behaviour.
- The maintainer's status notes live in a private knowledge base (gbrain `projects/silk`, newest
  dated entry). Outside contributors can ignore that.

## Layout

- `SilkCore/`: the spine as a pure-Swift package (parser, validator, polarity engine, ledger).
- `Silk/`, `Shared/`: the app. `SilkMonitor/`, `SilkShield/`, `SilkShieldAction/`: extensions.
- `SilkTests/`, `SilkUITests/`: app tests.
- `project.yml`: the XcodeGen spec. `Silk.xcodeproj` is generated from it.

## Run and test

```sh
xcodegen generate                # after editing project.yml; must leave the project unchanged
cd SilkCore && swift test        # the spine alone, seconds
scripts/ci.sh spine|unit|ui|release
scripts/ci.sh                    # everything, about 25 minutes
git config core.hooksPath .githooks   # once per clone
```

## Rules

- Every word the app says comes from `SilkCore/Sources/SilkCore/Strings.swift`. Nothing outside it
  may speak.
- The wall fails closed, and no notification permission, ever (README rules 4 and 5).
- Edit `project.yml`, never the generated project file.
- No signing material, provisioning profiles or `.env` in git (`.gitignore` lists them).
- Push branches by name only. Never `git push --tags`, `--all` or `--mirror`.
- Releases go through `scripts/release.sh`. Do not archive, upload or submit without the
  maintainer.
