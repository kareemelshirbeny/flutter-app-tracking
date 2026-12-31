# flutter-app-tracking

A skill for [Claude Code](https://code.claude.com/docs/en/skills) that adds tracking to a Flutter app. It asks what you want before it writes any code:

1. **Firebase only**: crashes, silent errors, slowness, screens and taps
2. **Firebase and TikTok**: the above, plus ads tracking
3. **Ads tracking only**
4. **Another platform**, such as Meta or Snapchat

It is a set of instructions, not a Dart package: Claude reads your app and writes the code to fit it.

## Install

For all your projects:

```bash
git clone https://github.com/kareemelshirbeny/flutter-app-tracking.git ~/.claude/skills/flutter-app-tracking
```

For one project, put `SKILL.md` in `.claude/skills/flutter-app-tracking/` inside it.

## Use

In your Flutter project, type `/flutter-app-tracking`, or ask in your own words, for example "add Crashlytics and TikTok tracking".

## Before you release

Ads and analytics change what you must declare in Google Play Data safety and App Store App Privacy. The skill lists what is left for you to do. Try the result on a real device before you ship it.
