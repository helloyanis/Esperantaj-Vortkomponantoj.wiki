# Search

In this section, you'll learn everything about how search works!

## How to search?

Open the search screen from the menu or the bottom app bar's magnifying glass icon!

As you type, it will automatically search through all of your components and try to form words!

## Which results appear?

If you searched for something that is a component, it will display this component as a result.

## Some things to note

- In case you can both build your search term from components, and there is also a component that exactly matches your search term, it will only show that component
- If multiple components have the same name and you only search for a component, it will only show the 1st one in the dictionnary (the oldest one you added)
- If the component was made correctly, it should still show correctly if you search for a full word that includes it, and you can edit it and delete it from there
- If the component you expect to show doesn't show, it might be because :
    - Its type (`prefikso`, `radiko`, `sufikso` is nonexistant or incorrect)
    - Its `Postpovas` or `Antaŭpovas` have values which are invalid
    - The component is not in the dictionnary
- Sometimes, search can wrongly detect ambiguous words. Which means it still shows, follows all the rules you gave it but it's not a valid word in Esperanto. This is probably because the word can be built in multiple ways with the components you have but it doesn't pick the right one. Currently, the search uses an algorithm which will rank all the possibilities, and pick the one that is most likely to be an actual word, however this algorithm can be flawed. If that happens, please contact me by opening an issue and giving me the word you try to search for and your dictionnary file.