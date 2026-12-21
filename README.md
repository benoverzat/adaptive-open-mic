# Adaptive Open Mic

A full-screen, ad-free karaoke lyrics app for iPad.

- **Sign up**: singers enter their name, the song, and the artist or show (typed or spoken with the mic buttons). The app finds the lyrics straight away and shows whether it found them.
- **Line-up**: the queue in order. Show anyone's lyrics, move people up or down, change a sign-up, remove someone (with Undo), put a singer back in line, or clear the list. "Next up" opens the first person in line, and the lyrics screen has a **Next** button for the following singer.
- **Quick search**: look up any song on its own.

Tap **Start** when the song begins. The lyrics follow LRCLIB's per-line timestamps, trailing the singing by a second and keeping the line being sung about a third of the way down the screen; it never goes above the title. Songs without timestamps scroll evenly over their length. The first and last word of each displayed line are bold.

Lyrics are fetched live from [LRCLIB](https://lrclib.net). The line-up is saved only on the iPad itself (in the browser's local storage). Open the site in Safari on the iPad and choose **Share → Add to Home Screen** to use it full screen.
