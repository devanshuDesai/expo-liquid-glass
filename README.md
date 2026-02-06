# Expo Liquid Glass Skill

An agent skill for building Liquid Glass interfaces in Expo React Native apps. Covers runtime-guarded glass surfaces, native tab bars, SwiftUI integration, and Apple HIG-aligned design patterns.

Skills follow the [Agent Skills](https://agentskills.io/) format.

## Available Skills

### expo-liquid-glass

Design and implement Liquid Glass UI in Expo React Native. Covers four implementation paths with runtime guards, fallbacks, and accessibility checks.

**Use when:**
- Adding glass/frosted/translucent effects to an Expo app
- Building iOS 26-style Liquid Glass tab bars or toolbars
- Using `expo-glass-effect`, `@expo/ui` SwiftUI integration, or `@callstack/liquid-glass`
- Needing HIG-aligned design guidance for glass surfaces

**Implementation paths:**
- `expo-glass-effect` - UIKit-backed glass for most RN screens (default)
- `@expo/ui` SwiftUI - Native SwiftUI glass modifiers and coordinated transitions
- `expo-router/unstable-native-tabs` - System Liquid Glass tab bars
- `@callstack/liquid-glass` - Third-party alternative for non-Expo RN

**What it covers:**
- Runtime availability guards with graceful fallbacks (BlurView, plain View)
- SDK 54 vs 55 migration for native tabs API
- Apple design rules: hierarchy, grouping, contrast, motion
- Accessibility: Reduce Transparency, legibility, touch targets
- Common failure modes and fixes

## Installation

```bash
npx skills add devanshuDesai/expo-liquid-glass
```

## Usage

Skills are automatically available once installed. The agent will use them when relevant tasks are detected.

**Examples:**
```
Add a floating glass toolbar to the home screen
```
```
Set up native Liquid Glass tab bars with expo-router
```
```
Create a glass chip component with proper fallbacks
```

## Skill Structure

```
skills/
  expo-liquid-glass/
    SKILL.md                                    # Main skill instructions
    references/
      apple-liquid-glass-design.md              # Apple design guidance
      callstack-liquid-glass.md                 # @callstack/liquid-glass setup
      expo-ui-swiftui.md                        # @expo/ui SwiftUI integration
      native-tabs.md                            # Native tab bar reference
```

## License

MIT
