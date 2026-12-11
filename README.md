<p align="center">
  <a href="README.md">English</a> · <a href="README_zh-CN.md">简体中文</a>
</p>

<p align="center">
  <img src="assets/icon.png" width="128" alt="Re:X app icon">
</p>

<h1 align="center">Re:X</h1>

<p align="center">
  <img alt="Android 12 or later" src="https://img.shields.io/badge/Android-12%2B-3DDC84?logo=android&amp;logoColor=white">
  <a href="https://modules.lsposed.org/"><img alt="LSPosed Modern API 102" src="https://img.shields.io/badge/LSPosed-Modern_API_102-5C6BC0"></a>
  <a href="https://t.me/re_x_mod"><img alt="Telegram" src="https://img.shields.io/badge/Telegram-join-26A5E4?logo=telegram&amp;logoColor=white"></a>
  <a href="https://ko-fi.com/1dot"><img alt="Ko-fi" src="https://img.shields.io/badge/Ko--fi-support-FF5E5B?logo=kofi&amp;logoColor=white"></a>
</p>

<p align="center">
  A LSPosed module for the New X Android app
</p>

> This is the official project page, documentation, and release repository for Re:X.

## Preview

<details open>
<summary>Preview screenshots</summary>

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/screenshots/timeline_alt.png" alt="Timeline and restored branding"><br>
      <strong>Timeline & restored branding</strong><br>
      <sub>Dynamic colors, the Twitter bird, birdhouse Home icon, M3 FAB with La Pluma icon, a cleaner navigation bar, and cats</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/screenshots/appearance.jpg" alt="Appearance and brand icons"><br>
      <strong>Appearance & brand icons</strong><br>
      <sub>System font, Twemoji 17.0.3, brand icons, media presentation, and 🥺</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/screenshots/dynamic_colors.jpg" alt="Dynamic color settings"><br>
      <strong>Dynamic colors</strong><br>
      <sub>Colors derived from your system wallpaper, Soft Accent, Material semantic colors, and a blue check that doesn't necessarily have to be blue</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/screenshots/fab_button.jpg" alt="FAB button"><br>
      <strong>FAB button</strong><br>
      <sub>Show/hide, Material 3 rounded rectangle with configurable color schemes</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/screenshots/navigation.jpg" alt="Navigation bar and drawer"><br>
      <strong>Navigation & layout</strong><br>
      <sub>Freely add or remove bottom navigation and drawer items</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/screenshots/features.jpg" alt="Features and enhancements"><br>
      <strong>Features & enhancements</strong><br>
      <sub>Grok cleanup, custom share domains, media downloads, post actions, and search result tab controls</sub>
    </td>
  </tr>
</table>

</details>

## Features

### Appearance & UI

- Use a Material 3 dynamic palette with system colors or a custom seed, with Soft Accent and Material semantic color modes.
- Replace X's default brand blue with a custom color when the dynamic palette is disabled.
- Apply Material 3 colors to the bottom navigation bar, with optional text labels, an opaque background, and a customizable English Notifications label.
- Toggle the experimental floating navigation bar.
- Make the standard Premium blue check follow the primary or tertiary theme color.
- Set separate splash screen colors for light and dark mode, with full support for the zoom-in animation for both the original 𝕏 logo and the Twitter bird.
- Hide the compose FAB.
- Replace the circular compose FAB with a Material 3 rounded rectangle and choose from different Material color schemes.
- Choose between X's default in-app floating notification, the old wide solid-color UI, or the newer compact UI with a blurred background that X has not enabled yet.
- Disable background blur in the interface.
- Independently choose the old, X default, or newer icon-based tab style for Home, profiles, Explore, and search details.
- Tint the brand icon at the top of Home with the theme color, as old Twitter did, instead of rendering it in black or white.
- Replace the 𝕏 logo with the Twitter bird, including a custom wing-flap animation for the Home pull-to-refresh indicator.
- Turn the new pull-to-refresh indicator on or off.
- Replace the Home navigation icon with the birdhouse icon.
- Replace the post FAB button icon with the quill icon.
- Use the system font instead of Chirp.
- Use Twemoji like the web app and old Twitter.
- Use Shared-element transitions to separately configure seamless zoom transitions when opening images, video shared-element transitions, and post zoom transitions, with a Default or Alternate style for post zoom transitions.
- Enable or disable a horizontal carousel for multi-image posts.
- Choose a predictive back style.
- Enable larger avatars in the timeline.
- Toggle X's new account switcher. Choose whether to use the new underlay sidebar.
- Customize the sidebar width under Appearance.

### Navigation & layout

- Freely show or hide Home, Explore, Grok, Notifications, and Chat in the bottom navigation bar.
- Set main and footer sidebar items to follow X, always show where supported, or hide.
- Add a Re:X settings entry to X's drawer.

### Timeline, search & profiles

- Hide promoted content in timelines and post replies.
- Hide the live Spaces bar at the top of the timeline.
- Hide the floating new-posts prompt at the top of the timeline.
- Hide the Upgrade to Premium button in the Home top bar.
- Prevent the Home timeline from refreshing automatically when the app starts or tab is switched.
- Remember and restore the last tab when the app starts.
- Remember and restore the last scroll position in the timeline when the app starts.
- Expose the "Open post links" option in X Settings → Timeline, and change how post links open there.
- Use Profile Disguise to change how your own display name, handle, and avatar appear locally on this device.
- Set profile media tabs to a single Media tab, separate Photos and Videos tabs, or a combined tab that opens to a chosen media type by default.
- Remove the standalone Reposts tab and return reposts to the Posts tab.
- Split Posts and Highlights.
- Hide the Subscriptions and Articles tabs.
- Undo the new oversized single-row layout for major actions such as Unfollow and Message.
- Hide the paid Subscribe button.
- Switch between the Android system photo picker and X's built-in post media picker.
- Choose which Top, Latest, People, Media, and Lists tabs appear in search results.

### Posts, sharing & media

- Download videos and GIFs at the highest available quality from the media long-press menu or fullscreen viewer, with a custom download path and filename template.
- Automatically convert and save GIFs as animated `.gif` files instead of the default .mp4, preserving source dimensions and frame timing.
- Show download and conversion progress and completion notifications for GIF conversion; allow Re:X notifications when prompted to receive them.
- Remove the “Ask Grok” and “Hide” items from the text selection menu.
- Add system Share, Translate, Define, and Process Text actions to the text selection menu, each configurable as shown directly, collapsed, or hidden.
- Replace share link domains with `twitter.com`, `fixupx.com`, `fxtwitter.com`, `xfixup.com`, or a custom domain.
- Remove tracking parameters from shared links.
- Hide the Grok button on post cards.
- Hide the Grok item in the image long-press menu.
- Hide the Grok button in the post detail toolbar.
- Independently manage the `Reply`, `Repost`, `Like`, `Dislike`, `Views`, `Bookmark`, and `Share` action buttons below timeline posts, the main post on the detail screen, other users' replies, and your own replies.
- Skip age-verification overlays on media.
- Preview poll results.

### Other features

- Browse and override Boolean Feature Switches in the built-in catalog, which is periodically refreshed from supported X versions, or add custom keys.
- View per-hook installation timings in Logs from the Re:X home screen.
- Back up and restore settings.

## Where does the “Re” come in?

After Hachidori stopped being maintained, I never found another LSPosed solution that really fit the way I use X. The `Re` is basically about picking up where this kind of module left off and starting fresh at the same time. Re:X is built from the ground up specifically for the refactored X Android interface.

It started simply because I couldn't stand that Premium users on iOS could customize their navigation bar while Android users still couldn't, so I added it myself. I'll probably keep adding things I personally want to change, and I want the module's own settings UI to feel pleasant too.

## Compatibility

| Requirement    | Supported / tested                                                                          |
| -------------- | ------------------------------------------------------------------------------------------- |
| Android        | Android 12 or later (API 31+)                                                               |
| Root           | Required                                                                                    |
| Framework      | A recent LSPosed build, or another compatible framework providing Modern Xposed API 101–102 |
| Target package | X for Android — `com.twitter.android` (not X Lite)                                             |
| Current target | The latest beta and prod branch versions whenever possible                                  |
| Tested with    | See the changelog                                                                           |

Re:X only targets the redesigned X interface introduced in 2026. The older pre-rewrite interface and legacy mode are not supported.

Re:X is adapted for specific X versions. After an X update, individual hooks may temporarily stop working when obfuscated structures change. Other versions use feature-based fallback matching where possible, but compatibility is not guaranteed.

## Updates, discussion & feedback

- **Stable releases:** [GitHub Releases](https://github.com/Xposed-Modules-Repo/one.dot.rex/releases)
- **LSPosed:** [LSPosed Modules Repository](https://modules.lsposed.org/)
- **Updates, discussion, feedback & suggestions:** [Telegram group](https://t.me/re_x_mod)
- **Developer:** [1Dot on GitHub](https://github.com/1-dot) · [Coolapk profile](https://www.coolapk.com/u/1414025)

When reporting a compatibility issue, please include your Re:X version, X version, and the specific option that stopped working. If hook errors are recorded, copy or share them from “Logs” on Re:X's home screen.

## Support Re:X

Re:X is free to use. If it makes scrolling X a little nicer, you can [support 1Dot on Ko-fi](https://ko-fi.com/1dot).

## Distribution

If you'd like to share Re:X, please share the official project page, Releases, LSPosed page, or Telegram group instead of re-uploading the APK.

See [TERMS.md](TERMS.md) for the rest of the distribution and modification guidelines.

## Notes & credits

Re:X is an independent third-party closed-source project. It is not affiliated with YouTube ReX, ReX Patches, or any other similarly named projects.

- [jdecked/twemoji v17.0.3](https://github.com/jdecked/twemoji/tree/v17.0.3): Twemoji graphics bundled with Re:X, used under CC BY 4.0. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for details.
- Developed and maintained by [1Dot](https://github.com/1-dot).
