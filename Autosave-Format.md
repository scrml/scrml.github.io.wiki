# Page

Pages save their name, nickname, and whether they are open or closed. The file starts with the page type and then takes the form
```
pageType
pageName
page nickname
o/c             //(open or closed)
```
## Chapter

Chapter files start with the page format where the first line is `chapter`. There is an additional line containing the page ids of the pages contained in the chapter, so they look like
```
chapter
chapterName
chapter nickname
o/c
firstPageId secondPageId ... lastPageId
```

## Statement

Statement files start with the page format where the first line is `statement`. After the `o/c` line is a `i/o` line for whether this statement is in the universe or not. Appended to the end of this is the output of the graph save.
```
statement
statementName
statement nickname
o/c
i/o                         //(in or out of the universe)
...graph file
```

# Graph

Graphs save their members. The file opens with a count of the members, so as to distinguish the members from any further information which can be appended after the members. Each member gets a new line. Members save their type and name first, and the first time a type is encountered it is given a name. Then the member lists its children by childName and id, all space separated. The member id can be determined by which line contains the member's information. If any further information is to be stored on the member line, the list of children can be terminated by a tab character `\t`.
```
3                                // there are 3 members
A 1 Set                          // member 0 (A) is type 1 and has no children, and type 1 is named Set
B 1\t...more info                // member 1 (B) is type 1, has no children, and has more information
AeB 2 Equals first 1 second 0    // member 2 (AeB) is type 2 (Equals) and has a child named first (B) and a child named second (A)
...                              // any further information about the graph
```