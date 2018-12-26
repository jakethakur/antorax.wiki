A general template for a mail:

```
Dom.mail.give(
    "Title in mailbox",
    NPC name displayed,
    NPC name in camelCase (used for finding image),
    "function to be called when opened (as a string)",
    [function parameters],
    [[items to be given when mail is closed]]
);
```

## Text mail

Here is the template for a mail that shows Dom.text.page().

```
Dom.mail.give(
    "Title in mailbox",
    NPC name displayed,
    NPC name in camelCase (used for finding image),
    "text.page",
    ["Title when mail is opened",
    "Text",
    true, [], [], [[Items.currency[5]]]], [[Items.currency[5]]]
);
```