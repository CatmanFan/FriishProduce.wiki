The current FriishProduce GUI uses a *.json text-nased system for localization purposes, with the English strings stored internally and other languages externally within a folder. The instructions to create a localized *.json file are similar to that of the FriishProduce Legacy interface. (see footer)

Currently, the language metadata is stored as follows, at the top of the language file:

`"language": "{ISO language code}",`<br>
`"author": "{your nickname/name here}",`<br>
`"application_title": "{FriishProduce title or transliteration}"`

You can modify the remainder of the strings both using the original English text and the left-side ID of the string as references.

**Please note that as there are constant major changes still being made, the original English strings list may be subject to periodic changes.**

***

* If you would like to contribute your translation here, please feel free to send in your JSON [as a pull request](https://github.com/CatmanFan/FriishProduce/pulls).
* If you would like to translate the [legacy interface](https://github.com/CatmanFan/FriishProduce/wiki/FriishProduce-Legacy) manually, go to [FriishProduce Legacy ‐ Translation](https://github.com/CatmanFan/FriishProduce/wiki/FriishProduce-Legacy-%E2%80%90-Translation).