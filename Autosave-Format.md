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

Graphs save their members. The file opens with a count of the members. This is so that more information can be stored after the members. Each member gets a new line. Members save their type and name first, then their children by childName and id, then a tab character `\t`. The member id can be determined by which line contains the member's information. Any extended information for the member can be placed after the tab.
```
3                           // there are 3 members
1 A\t                       // member 0 (A) is type 1
1 B\t                       // member 1 (B) is type 1
2 AeB first 1 second 0\t    // member 2 (AeB) is type 2 and has a child named first (B) and a child named second (A)
...                         // any further information about the graph
```