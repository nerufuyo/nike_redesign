<img src=".github/banner.jpg" alt="Nike Redesign: the title on a 12 column grid, with the type sizes and colors of its theme" width="100%">

# Nike Redesign

A practice redesign of the Nike app in Flutter that starts where a redesign should: with the type and the colors. It's unofficial, and Nike has nothing to do with it.

**The theme**, in `lib/common/config/theme.dart`:

| Part | Values |
|---|---|
| Type sizes | 28, 24, 20, 16, 14, 12 |
| Colors | `#000000`, `#F5F5F5`, `#FFFFFF`, and `#B00020` for errors |
| Modes | A light theme, which the app uses, and a dark one that is ready to switch on |

**The app** so far is a splash screen with the logo and a home screen that greets you by the name in `user.json`. Products and other screens aren't there yet.

Run it with `flutter pub get` and `flutter run`.
