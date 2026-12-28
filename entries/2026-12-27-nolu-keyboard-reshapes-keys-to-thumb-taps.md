# Nolu: a phone keyboard that learns where the thumbs land and reshapes its keys

**X post:** https://x.com/ta1yo1022/status/2137180338984272371  
**Author:** TAI (@ta1yo1022), Mitou Junior Super Creator 2024, per the X bio · posted 2026-12-27 (UTC) · 1,440 likes, 80 replies  
**Source:** the post, the attached video, the author's replies, and the Nolu site (https://nolu.yunio-llc.com/en/)

## What it is
TAI introduces a keyboard that "blames itself" for typos. The claim is that it learns where the thumbs actually land and reshapes the keys to fit those taps.

In a reply, the author names it Nolu and says it is coming soon to iOS and Android, with a waitlist. Another reply says an English version of the website is up, that the English iOS app is ready, and that Android is coming later, with the layout being tuned against Gboard. A later reply says the iOS version should be out within about 3 days and Android within about a week, if things go smoothly. The author also says iOS does not currently give third-party keyboards access to the system's two-factor autofill suggestions, and that alternatives are being looked into.

The video opens on a dark keyboard where a tap lands between the t and y keys, then shows the title card "the keys moved?". Later frames show a slightly tilted, irregular QWERTY labelled as Nolu, with the line "Keys that fit your fingers." A training screen asks the user to type a few lines, including a pangram, and says to tap inside the frame where the highlighted key is expected, skipping spaces. The video also shows a reshaped QWERTY mid-word and a 12-key flick layout, then two phones, one light with the flick layout and one dark with QWERTY. It ends with App Store and Google Play badges, "Coming soon", and nolu.yunio-llc.com.

The English site describes the same loop. A demo lets a visitor try the same word on standard, right-hand and left-hand sample layouts, and says that in the app the taps shape the keys. After a few practice lines, Nolu shapes the keys around the taps. Keys can be moved, widened, or spaced differently. One layout can be saved for a single thumb and another for both hands. Holding the globe key switches between QWERTY and 12-key flick, in light and dark mode. The site says taps and layout training stay on the device, and that the default layout can be used with Full Access off. It says Nolu is planned as a free launch on iPhone, iPad and Android.

Replies are mixed. Several people say phone keyboards already adjust touch targets or prediction, and ask what is different. One reply says the idea looks good visually, but people type with one hand, two hands, or by swiping, and that key prediction may be more useful than moving the keys. Another says that once the keys move, the feel of pressing them changes and new areas become active, which could cause more trouble later. Someone asks whether typing data leaves the app. Others ask for TestFlight or an Android version.

## Thread highlights
> **@ta1yo1022:** I made a keyboard that blames itself for your typos.

> **@ta1yo1022:** It learns where your thumbs actually land and reshapes the keys to fit.

> **@ta1yo1022:** It's called Nolu. Coming soon to iOS and Android.

> **@Balavor:** Visually – cool idea. But users type with one hand, two hands, sometimes switch hands if one is busy, not to mention swipe typing. Fun idea, but having proper key prediction feels better than adjusting the UI.

> **@NatalySturza:** tho I think once the keyboard changes, the keys will feel different to press and new areas will become active

## Implications
- **General 3D and game dev:** on-screen controls have the same problem as keys: the touch target a player hits is not always the drawn button. A layout learned from where thumbs actually land is a possible pattern for mobile game controls, with separate layouts for one-thumb and two-hand grips.
- **Blender/Unity:** not discussed. A Unity or native mobile game that draws its own virtual stick or buttons could still log touch offsets and compare them with the drawn hit areas.
- **Agent workflows:** the public material is a demo and a product page, not a method an agent can reproduce. The useful constraint to keep is that layout learning is described as on-device.
- **Model compression:** not discussed.
- **Experiment:** on a phone, record where taps land relative to each key centre during a short typing sample, then compare a fixed layout with one whose key bounds are shifted toward those offsets, and count typos before and after.

## Tags
`ui` `mobile` `ios` `android` `design` `personalization` `on-device`
