There are several builtin tags, which can be used out of box!

- [Bold](#bold)
- [Underlined](#underlined)
- [Italic](#italic)
- [Color](#color)
- [Line breaks](#line-breaks)
- [Link](#link)
- [Monospace](#monospace)
- [Reset](#reset)
- [Translation](#translation)
- [Gradients](#color-gradients)
- [Transitions](#color-transitions)

## Bold

**Preview: Hello World!**

![IMG](https://i.imgur.com/rU1fuLj.png)

**Tags:**

````html
<strong>Hello World!</strong>
<bold>Hello World!</bold>
<b>Hello World!</b>
````

## Underlined

<u>Preview: Hello World!</u>

![IMG](https://i.imgur.com/U6XmuoD.png)

**Tags:**

````html
<underlined>Hello World!</underlined>
<underline>Hello World!</underline>
<ul>Hello World!</ul>
````

## Italic

_Preview: Hello World!_

![IMG](https://i.imgur.com/YYa9ca1.png)

**Tags:**

````html
<italic>Hello World!</italic>
<em>Hello World!</em>
<i>Hello World!</i>
````

## Monospace

``Preview: This text is monospaced``

![IMG](https://i.imgur.com/9IUGbC6.png)

**Tags:**

````html
<monospaced>Hello World!</monospaced>
<monospace>Hello World!</monospace>
<mono>Hello World!</mono>
````

## Color

Applies the color to the text.

![IMG](https://i.imgur.com/5Yyyjo6.png)

**Tags:**

````html
<color:COLOR>Hello World!</color>
<colour:COLOR>Hello World!</colour>
<c:COLOR>Hello World!</c>
````

````html
<COLOR>Hello World!
````

**Arguments:**

- `COLOR` — Any valid color ([Supported Color Format](https://github.com/Koboo/hytale-messagetags/wiki/Supported-Color-Formats))

**Notes**

- Dynamic colors have no closing tag
- Close dynamic colors by using the ``<r/>`` tag or ``<reset/>``

## Line breaks

Inserts a new line break using `\n`

![IMG](https://i.imgur.com/0jpsgDy.png)

**Tags:**

````html
<linebreak/>
<br/>
````

## Link

[Preview: This text has an embedded link](https://github.com/Koboo/hytale-messagetags)

![IMG](https://i.imgur.com/vnAX7Yo.png)

**Tags:**

````html
<link:URL>Hello World!</link>
<url:URL>Hello World!</url>
````

**Arguments**

- `URL` — Any valid URL

## Reset

Closes any unclosed styles and tags.

![IMG](https://i.imgur.com/OADPDqk.png)

**Tags:**

````html
<reset/>
<r/>
````

## Translation

Inserts the message from the resource files translations based on the given translation key.

![IMG](https://i.imgur.com/gz8eVYG.png)

**Tags:**

````html
<translation:TRANSLATION_KEY/>
<lang:TRANSLATION_KEY/>
````

**Arguments:**

- `TRANSLATION_KEY` — Any valid resource file translation

**Notes:**

- Translations don't support gradients because the actual text gets parsed by the client.

## Color Gradients

Adds the gradient to the following text.

![IMG](https://i.imgur.com/GmgzGz3.png)

**Tags:**

````html
<gradient:COLOR:COLOR:COLOR>Hello World!</gradient>
<grnt:COLOR:COLOR:COLOR>Hello World!</grnt>
````

**Arguments:**

- `COLOR` — Any valid color ([Supported Color Format](https://github.com/Koboo/hytale-messagetags/wiki/Supported-Color-Formats))

## Color Transitions

Adds the transition to the following text.

![IMG](https://i.imgur.com/exwSw76.png)

**Tags:**

````html
<transition:COLOR:COLOR:COLOR:PHASE>Hello World!</transition>
<trnsn:COLOR:COLOR:COLOR:PHASE>Hello World!</trnsn>
````

**Arguments:**

- `COLOR` — Any valid color format ([Supported Color Format](https://github.com/Koboo/hytale-messagetags/wiki/Supported-Color-Formats))
- `PHASE` — A number between 0 and 1