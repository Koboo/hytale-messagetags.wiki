This library can support 2 different color formats. You can describe a color in their hexadecimal values or register custom `NamedColor`.

**Hexadecimal:**
- `#ffffff`

**Named colors:**
- `white`


**Notes:**

- All formats are functionally equivalent and can be mixed freely
- You can register your own ``NamedColor``
- You can override existing ``NamedColor``


## Named and legacy colors

The builtin named color represents the legacy color codes from Minecraft.


| Name        | ColorCode | Hexcode |
|-------------|-----------|---------|
| Black       | 0         | #000000 |
| DarkBlue    | 1         | #0000AA |
| DarkGreen   | 2         | #00AA00 |
| DarkAqua    | 3         | #00AAAA |
| DarkRed     | 4         | #AA0000 |
| DarkPurple  | 5         | #AA00AA |
| Gold        | 6         | #FFAA00 |
| Gray        | 7         | #AAAAAA |
| DarkGray    | 8         | #555555 |
| Blue        | 9         | #5555FF |
| Green       | a         | #55FF55 |
| Aqua        | b         | #55FFFF |
| Red         | c         | #FF5555 |
| LightPurple | d         | #FF55FF |
| Yellow      | e         | #FFFF55 |
| White       | f         | #FFFFFF |

You can easily inline legacy color codes using the symbols ``§`` and ``&``.

````html
<bold>This is &6my §a§mawesome &rmessage, which uses legacy color codes!</bold>
````

![IMG](https://i.imgur.com/xohJ1tL.png)


**Notes:**

These legacy formatting codes are also supported:

- `l` for **bold**
- `n` for <u>underlined</u>
- `o` for _italic_
- `r` for resetting
