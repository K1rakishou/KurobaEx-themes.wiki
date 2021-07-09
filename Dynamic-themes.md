## There is a set of user-created themes, you can find them [here](https://github.com/K1rakishou/Kuroba-Experimental/issues/203)

The app has only two themes: Light and Dark. 

You can switch between them manually (by clicking the sun/moon icon in the drawer) or you can just leave it to your system (only works on Android Q and above and is disabled by default. To enable it back go to Settings -> Theme -> Click three dot menu -> Uncheck "Ignore system Day/Night mode").

If you want to create your own theme, the easiest way to do it is:

- Go to settings -> Appearance -> Theme.
- Export the default theme (light or dark).
- Change colors/theme name/etc.
- Import it back. (As of v0.5.X you can import it directly from clipboard, meaning you can copy the theme json and then click "Import from clipboard" in themes settings screen).

You can also use this example to start creating your own theme (it's the default dark theme).

```
{
  "name": "Kuroneko",
  "is_light_theme": false,
  "light_nav_bar": true,
  "light_status_bar": true,
  "accent_color": "#e0224e",
  "primary_color": "#090909",
  "back_color": "#171616",
  "back_color_secondary": "#171717",
  "post_details_color": "#7b7b85",
  "post_highlight_quote_color": "#612c38",
  "post_highlighted_color": "#60947383",
  "post_inline_quote_color": "#794e94",
  "post_link_color": "#ab4d7e",
  "post_name_color": "#996878",
  "post_quote_color": "#ab4d63",
  "post_saved_reply_color": "#6078616c",
  "post_spoiler_color": "#000000",
  "post_spoiler_reveal_text_color": "#ffffff",
  "post_subject_color": "#d5a6bd",
  "post_unseen_label_color": "#bf3232",
  "text_color_hint": "#7b7b85",
  "text_color_primary": "#aeaed6",
  "text_color_secondary": "#8c8ca1",
  "bookmark_counter_has_replies_color": "#ff4444",
  "bookmark_counter_normal_color": "#33b5e5",
  "bookmark_counter_not_watching_color": "#898989",
  "divider_color": "#1effffff",
  "error_color": "#ff4444"
}
```

Theme colors are represented as a hexadecimal ARGB values starting with "#" symbol (It can be omitted as well as the alpha which will be defaulted to 0xff).
Basically for color "#ff123abc" valid forms are: "#123abc", "123abc", "123ABC".

- "back_color_secondary" was introduced in v0.10.x. This color is used for post background in catalog (grid/stagger) mode and also it's used in SavedPosts screen and LocalArchive screen. By default, it's calculated automatically based on "back_color" (either makes it darker or brighter).

#### Colors guide is here:

https://github.com/K1rakishou/Kuroba-Experimental/blob/develop/docs/themes/new_theme_colors_1.png

https://github.com/K1rakishou/Kuroba-Experimental/blob/develop/docs/themes/new_theme_colors_2.png

https://github.com/K1rakishou/Kuroba-Experimental/blob/develop/docs/themes/new_theme_colors_3.png

https://github.com/K1rakishou/Kuroba-Experimental/blob/develop/docs/themes/new_theme_colors_4.png

https://github.com/K1rakishou/Kuroba-Experimental/blob/develop/docs/themes/new_theme_colors_5.png