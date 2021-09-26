## Scoop
Get [Scoop](https://scoop.sh) installed (doesn't require Admin), then you are done. Scoop doesn't require `git` to get it installed, BUT update operations require `git`; be sure to get it installed. Skip if git is installed on System Level.

`chezmoi` binary installation on Windows is done by Scoop. You'll need to add a bucket then install it. The installation procedures:
```bat
> scoop bucket add twpayne https://github.com/twpayne/scoop-bucket
> scoop install chezmoi
```

Some software aren't available on Scoop or need to be run on Administrator or scoop is the least choice to get it installed. There is a list for it later.

## Developments Setup

### Softwares
- `vscode` - or `vscodium`; lighter, but certain extensions are not available.
- `micro` - it's `nano`, but with super power.
- `cmder` - be sure it's `cmder-mini` so you don't have to get `git` installed twice.
- `msys2` - only needed for C/C++ developments; it's big.
- `vagrant` - easier way to boot up a vm. It requires `virtualbox`.

### Languages
- `java` - Minecraft. 16 is shipped with Development Kits (no JRE), so you get the whole language.
- `python` - Mostly for `pip` to get *surprisingly useful* softwares installed.
- `nodejs` - `npm`; a very your last option.
- `php` - At least it isn't `perl`. Be sure `composer` in installed too.

## Fun
- `youtube-dl`
- `gallery-dl`
- `scrcpy`
- `dosbox`
- `antimicro`
- `deluge`
- `aria2`
