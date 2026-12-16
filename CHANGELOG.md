# Changelog

What each release changed, in the words of someone who wanted to know whether to
install it.

The release workflow reads the section matching the tag and puts it at the top of
the release page, with the merged pull requests listed underneath. A tag whose
section is missing fails the build rather than publishing a release with nothing
to say for itself, which is the same bargain the version check makes.

## v1.1.0

**Smooth scrolling.** A VT100 or VT220 could be told to slide the screen up a
couple of scan lines per refresh instead of jumping a whole character cell when a
line arrived — DECSCLM. It is on by default at 20 lines a second, which is about
three times what the hardware managed; six lines a second was authentic and was
why everybody turned it off. Set it with `scroll <n>` at the local prompt,
`--smooth-scroll <n>`, or `smooth-scroll` under `[display]`, and `0` restores the
jump scroll exactly.

The scroll never delays output to keep up with itself. When lines arrive faster
than it can retire them the animation snaps instead of falling behind, because the
line rate is the promise and this is decoration over it. `CSI ? 4 l` from a program
still forces the jump scroll.

**A quieter title bar.** The window handed Windows a fresh title after every
presented frame, up to the refresh rate while output was arriving and about ten
times a second when idle. Each one redrew the caption, refreshed the taskbar
thumbnail and raised an accessibility event, whether or not the text had moved. It
now sets the title only when it changes.

**Releases report their own version.** The tag is now the version the binary is
built with, so an exe from v1.1.0 says 1.1.0 in its About panel and its file
properties. Before this it reported whatever the csproj said, no matter what it was
tagged.

**Diagnostics.** `shot --mid-scroll <0-1>` stops a smooth scroll part-way through a
cell, in the same spirit as `--fade` for phosphor persistence: both effects live
between frames, so a still cannot show them without being told where to stop.

**Dependencies.** System.Drawing.Common 9.0.0 to 11.0.0, and the test tooling kept
current. Every shipped typeface was checked to rasterize byte for byte identically
across the upgrade, since nothing in the test suite covers that dependency.

## v1.0.0

First public release.
