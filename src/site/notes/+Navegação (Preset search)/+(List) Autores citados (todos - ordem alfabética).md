```dataview
TABLE AS Number FROM length(file.inlinks) "§Autores citados pelos artigos filtrados" WHERE any(file.inlinks, (link) => contains(link.source_sample, "Yes")) SORT file.name ASC
```