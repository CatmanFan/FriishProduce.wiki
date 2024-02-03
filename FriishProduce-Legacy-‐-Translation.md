FriishProduce Legacy uses a JSON file system to handle text strings, which can be easily localized to your language.

## Steps
**1.** Go to the "FriishProduce/langs/" directory. This should be where .json files for language strings are stored.

***

**2.** Create a new .json using the "en.json" (English) file as a template, and rename your copy to "*xx{-XX}*.json", where the filename indicates the ISO 639-1 code of your language (e.g. if it's Japanese, "ja.json", or "pt-BR.json" for Brazilian Portuguese).

***

**3.** Open the .json using a text editor, then edit the values in "metadata" section, which looks like this:
```
{
  "metadata": {
    "code": "xx-XX",
    "name": "Langue",
    "author": "Auteur"
  },
```
Again, "*xx*" should be the filename/ISO code representing the language, with "name" being the native name.

***

**4.** Afterwards, simply translate the values of each English string following the metadata. These are listed in the style of a <string, string> Dictionary. Example:
```
  "example": {
    "c000": "1st string to edit",
    "c001": "2ème chaîne à modifier",
    "c002": "Tercera cadena a modificar"
  }
```
You can also remove any string that you don't need to be translated. **A reminder to make sure to not change the key names on the left-hand side, otherwise your translated text may not be formatted or your JSON may not be detected correctly.**

***

***Note:** If a new version is released, you may likely need to update your translation file accordingly based on changes done to the en.json.*