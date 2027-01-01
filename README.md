<h3 align="center">
	<img src="https://raw.githubusercontent.com/catppuccin/catppuccin/main/assets/logos/exports/1544x1544_circle.png" width="100" alt="Catppuccin"/><br/>
	<img src="https://raw.githubusercontent.com/catppuccin/catppuccin/main/assets/misc/transparent.png" height="30" width="0px" alt=""/>
	Catppuccin for <a href="https://ardia.dev/">Ardia</a>
	<img src="https://raw.githubusercontent.com/catppuccin/catppuccin/main/assets/misc/transparent.png" height="30" width="0px" alt=""/>
</h3>

<p align="center">
	<a href="https://github.com/V1CeVersaa/ardia/stargazers"><img src="https://img.shields.io/github/stars/V1CeVersaa/ardia?colorA=363a4f&colorB=b7bdf8&style=for-the-badge" alt="Stars"/></a>
	<a href="https://github.com/V1CeVersaa/ardia/issues"><img src="https://img.shields.io/github/issues/V1CeVersaa/ardia?colorA=363a4f&colorB=f5a97f&style=for-the-badge" alt="Issues"/></a>
	<a href="https://github.com/V1CeVersaa/ardia/graphs/contributors"><img src="https://img.shields.io/github/contributors/V1CeVersaa/ardia?colorA=363a4f&colorB=a6da95&style=for-the-badge" alt="Contributors"/></a>
</p>

<p align="center">
	<img src="assets/preview.webp" alt="Catppuccin for Ardia in Latte, Frappé, Macchiato, and Mocha"/>
</p>

## Previews

Rendered in Ardia 0.2.53.

<details>
<summary>🌻 Latte</summary>
<img src="assets/latte.webp" alt="Ardia in Latte"/>
</details>
<details>
<summary>🪴 Frappé</summary>
<img src="assets/frappe.webp" alt="Ardia in Frappé"/>
</details>
<details>
<summary>🌺 Macchiato</summary>
<img src="assets/macchiato.webp" alt="Ardia in Macchiato"/>
</details>
<details>
<summary>🌿 Mocha</summary>
<img src="assets/mocha.webp" alt="Ardia in Mocha"/>
</details>

## Usage

1. Choose one pair and click **Download raw file**. If you only use Latte, any pair works.
   - [🌻 Latte + 🪴 Frappé](themes/frappe/catppuccin.json)
   - [🌻 Latte + 🌺 Macchiato](themes/macchiato/catppuccin.json)
   - [🌻 Latte + 🌿 Mocha](themes/mocha/catppuccin.json)
2. Save `catppuccin.json` in `~/.config/ardia/themes/`. Create the folder if needed.
3. Set `"theme": "catppuccin"` in `~/.config/ardia/config.json`. For a new file, use `{"theme": "catppuccin"}`.

> [!NOTE]
> Choose a mode under **Settings → Appearance → Look → Theme**.
>
> - **Light** uses 🌻 Latte.
> - **Dark** uses the dark flavor you chose in step 1.
> - **Automatic** switches between the two to match your system.

## 🙋 FAQ

**Can I set the mode in `config.json`?**

Yes. To follow your system, set `appearance` to `"auto"` inside `settings`. Use `"light"` or `"dark"` for a fixed mode.

```json
{
  "theme": "catppuccin",
  "settings": {
    "appearance": "auto"
  }
}
```

Omit `appearance` if you prefer to switch modes in Ardia. [Ardia reapplies your config](https://ardia.dev/docs/config#configjson) on startup and whenever you save the file.

**Why isn’t my profile switching modes?**

[Profiles can have their own light or dark setting](https://ardia.dev/docs/appearance#profile-colors). Under **Settings → Profiles**, enable **Use Ardia’s light or dark mode in every profile**. Incognito windows always use dark mode.

**Where is the config folder on Windows or Flatpak?**

Use `%USERPROFILE%\.config\ardia\` on Windows or `~/.var/app/dev.ardia.Ardia/config/ardia/` on Flatpak. See [Ardia’s config guide](https://ardia.dev/docs/config#the-config-folder) for details.

**How do I match the sidebar in the previews?**

Ardia sets the sidebar tint per profile. Under **Settings → Profiles → Theme**, double-click the color point and enter `#96A1F7`. Set **Intensity** to **4%** and **Grain** to **0%**.

**How do I change the dark flavor or reset the theme?**

Replace `themes/catppuccin.json` with another pair from step 1. Latte stays the same. To restore Ardia’s default theme, set `"theme": null` in `config.json`. If you changed the sidebar tint, reset it separately in **Settings → Profiles**.

**Can I use a different accent?**

Yes. To regenerate all three files with Mauve, run [Whiskers](https://github.com/catppuccin/whiskers) from the repository root, then install the file you want.

```sh
whiskers templates/ardia.tera --overrides '{"accent":"mauve"}'
```

## 💝 Thanks to

- [V1CeVersaa](https://github.com/V1CeVersaa)

&nbsp;

<p align="center">
	<img src="https://raw.githubusercontent.com/catppuccin/catppuccin/main/assets/footers/gray0_ctp_on_line.svg?sanitize=true" alt=""/>
</p>

<p align="center">
	Copyright &copy; 2021-present <a href="https://github.com/catppuccin" target="_blank">Catppuccin Org</a>
</p>

<p align="center">
	<a href="LICENSE"><img src="https://img.shields.io/static/v1.svg?style=for-the-badge&label=License&message=MIT&logoColor=d9e0ee&colorA=363a4f&colorB=b7bdf8" alt="MIT License"/></a>
</p>
