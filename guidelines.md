[[Index|home]]

# Guidelines

## Editing Mechanics

- [Docs on Github wikis](https://help.github.com/articles/about-github-wikis). You can edit this Wiki either online in the GUI or you can work from a local git repository and push/pull updates.
- Wiki pages should be written in [Markdown](http://daringfireball.net/projects/markdown/). This is a markup language that is very readable in plaintext form and compiles to HTML. If you read the top part of [this page](https://daringfireball.net/projects/markdown/basics) you should be good. You can look at the source of the current page or of [[Q26|26]] as examples. To view the source, click "Edit".
- All question pages already have a basic skeleton. This consists of three sections: "Question", **Answer**, and **Refs**, each of which is under a level-three markdown header. The **Question** sections are already filled in and probably shouldn't be edited. Please respect the structure to keep things consistent.
- At the top of the index you'll see indicators for how many questions are completely answered and reviewed, are answered but unreviewed, have partial answers, and are blank. There are also bullets under individual questions if those questions have TODO items (see below). I have a script that I run periodically to update these indicators, so you don't need to worry about updating this when you add something.
- The pages that filter questions by completion status are also updated by script, so don't expect those pages to reflect your edits immediately.

## Answer Section

- Answers should be formatted as a series of referenced bullet points. Each point should capture a key concept (maybe with a clarifying note) and provide one or more references to a source of more information. Underneath this primary section, longer-form text, images/etc can be placed if useful. However, the answer area should be kept free of redundancy.
- When possible, provide citations to **specific pages or sections** of a textbook or review paper. This can be arduous, but its a big timesaver when you need to go back and get more detail about specific statement. See [[Q26|26]] for examples.
- If you find a passage that hits the nail on the head without extraneous information, there's no reason not to paste it into the wiki directly (cited of course).
- if you've only partially answered a question, add one or more lines that start with "TODO" to  the end of your answer that specify what is missing. Use only one line per item. The contents of these lines will be shown in the index and can alert other Wiki users to places where help is needed. Please adhere to the specified format exactly since I'll be using a script that searches the Wiki for these lines. For example:

```
### Answer

blah blah neuron blah synapse blah sensation blah god blah life blah purpose

TODO: add detail to the description of the mechanism by which God intervenes in the brain to initiate neuronal firing
```

- if you judge an answer to be complete, indicate this at the bottom with a line that starts with "COMPLETE" followed by your name
- to mark completion of an official review, add a line after the completion signature that starts with "REVIEWED" followed by your name


```
### Answer

...

COMPLETE: Sean Mackesey
REVIEWED: Charles Garfinkle
REVIEWED: Kata Slama
```

## Reference Section

- The **Refs** section of the page should contain the full citation (probably at the chapter or paper level-- don't just refer to a textbook as a whole).
- It may be a good idea to add a sentence or two explaining what this reference provides, especially if there are multiple references. Put these sentences in parentheses after the entry.
- When citing in the text of your response, if possible refer to page numbers and use the syntax (first-author & last-author pstart-end). For example: `(Kandel & Schwartz p125-128)`. If the name of the full reference is obvious, feel free to abbreviate the author names to their first letter: `(K&S p125-128)`.
- Because a vast number of citations are likely to come from Kandel & Schwartz, we can use use shortcuts. Cite it in the **Refs** section as "Kandel & Schwartz 5e".
- If you are using PDFs, *make sure you use the real page number and not the PDF page number*. It's easy to get tripped up here.
- Example **Refs** section:

    - Kandel & Schwartz 5e, Ch8. (Contains very general summary of transmission)
    - Kandel & Schwartz 5e, Ch12. (Has a lot of detailed analysis and discussion of experiments.)
