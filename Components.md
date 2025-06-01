# Word components

In this page you will find out more about word components, what they are and how to use them!

## What is a word component?

A word in Esperanto (For example, `Malgrandaj`) can be decomposed into multiple parts, called components, which all add a bit of meaning to the word. In our example, we can decompose it as :

- `Mal`, which means "The opposite of..."
- `Grand`, which means "Big"
- `A`, which means the word is an adjective
- `J`, which means the word is plural

From all of this, we can understand that the word means "Small" towards multiple things (as in "These people are small") : An adjective, that's the opposite of big and plural!

## Why use word components?

A classic dictionnary only has a system like `Word = Meaning`. This can work for most languages, but Esperanto is made to play with those components to create the word you need. Which means with a classic dictionnary, if you looked for our example `Malgrandaj` (assuming you're a complete beginner and had no lessons whatsoever), you would probably find `Malgranda` and have no idea why the `J` is for (classic dictionnaries don't have plural forms), and you might not know why `Malgranda` means small which helps a lot to memorize.

With components, you would find that `Mal` means "The opposite of" and then know how to say every antonym of every word you already know! It's a smarter way to learn!

## How do I use components?

### When first starting the website

At first, there will be no components stored in the site's database. The tool is completely new at the time I'm writing this and no full dictionnary was made yet. However, you can either add your own components (See below), or import some pre-made ones (See the dictionnaries page on the sidebar of this wiki).

### Adding components

Open the menu and click on the `+ Aldoni Novan Komponenton` to access the component creation screen. There, you'll find a few fields to fill!

> The website will automatically change text typed in the x-system (`cx`, `gx`) into the appropriate accented letter as you type!

Let's add the component `Mal` from the word `Malgrandaj` :

- `Teksto de komponento` :
    
    The text of your component. In our example, we type `Mal`. It's case sensitive, which means the capital letters will appear in the component name in the component list, but search is case insensitive, so later on, searching for this component with or without capital letters will lead to the same result. (Multiple components can have the same name so be careful!)

- `Tipo de komponento` :

    Words always follow this pattern :

    `Prefix(es)` -> `Radical (just one)` -> `Suffix(es)`

    - Select `Radiko` if it's the word root. In our example, `grand` is the word root.
    - Select `Prefikso` if it's a prefix, placed before the word root. Here, `Mal` is a prefix
    - Select `Sufikso` if it's a suffix, placed after the word root. Here, `a` and `j` are suffixes.

- `Antaŭpovas` :
    
    The components that can be placed before the current word root, separated by a comma. For example, for the plural indicator `j` can be placed after either `a` or `o`, so you can enter `a,o`.

    You can also type the words `radiko`, `prefikso`, `sufikso` to specify any radical, prefic or suffix is allowed.

    You can also leave the field empty to specify that anything is allowed.

    This field is used during search and if not filled properly, the words will not show when you search for them

- `Postpovas`

    Same as above but for components after this one.

- `Difino`

    The definition of your component! This will show in the list and if you search for it.

You can click save and your component will be added!

### Searching for components

Your components are either displayed in the component list or if you search for them. When viewing them, you can edit them or delete them by clicking on the pen and trash icon respectively.

### Deleting components

You can delete components one by one by clicking on the trash icon, or delete them all at once (Be careful! Make a backup!) using the button situated at the bottom of the component list.