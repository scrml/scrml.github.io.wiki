# Chapter

Chapters save their name, nickname, whether they are open or closed, and what pages they contain. The file starts with the line 'chapter' which means this page is a chapter. The format is
```
chapter
ChapterName
ChapterNickname
open/closed (o/c)
firstChildPageId secondChildPageId ... lastChildPageId
```

# Graph

Graphs save their members. The file starts by saying how many members it has, then it lists the members each on a new line. Members save their type first, then their children by name then id, then a tab character `\t`. The member id can be determined by which line contains the member's information. Any further information for the member can be placed after the tab.
```
3                          // number of children
1\t                        // member 0 is type 1
1\t                        // member 1 is type 1
2 first 1 second 0\t       // member 2 is type 2 and has a child named first (member 1) and a child named second (member 0)
```