We want to make Annotorious available in as many languages as possible. If you want to help: providing a translation is easy - and because Annotorious doesn't have many labeled user interface elements, it's also not a lot of work.

## How to add a new translation

The user interface labels are part of the `recogito-client-core` package, [located here](https://github.com/recogito/recogito-client-core/tree/master/src/i18n). In this folder you will find
`messages` files, one for each available translation. 

Each `messages` file is a dictionary of the default English labels and their translations. For example, 
here's what the German translation file `messages_de.json` looks like.

```json
{
  "Ok": "Ok",
  "Cancel": "Abbrechen",
  "Close": "Schliessen",
  "Add a comment...": "Kommentar schreiben...",
  "Add a reply...": "Antwort schreiben...",
  "Add tag...": "Tag..." 
}
``` 

