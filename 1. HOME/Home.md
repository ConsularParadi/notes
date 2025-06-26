
```dataviewjs
const pages = dv.pages().where(p =>
  p.file.tags &&
  p.file.tags.some(t => t.startsWith("#projects/")) 
);

// Extract unique tags like #projects/X
const tags = new Set();

for (let p of pages) {
  for (let tag of p.file.tags) {
    if (tag.startsWith("#projects/")) {
      tags.add(tag);
    }
  }
}

const results = [];

for (let tag of tags) {
  const projectName = tag.split("/")[1];
  const file = dv.page(projectName); // Looks for "X.md"
  results.push([file.file.link, file.status]);
  }

dv.table(["File", "Status"], results);
```


```dataviewjs
const pages = dv.pages();

const notTags = new Set(["#projects", "#meta"])

const recent = pages
    .where(p => p.status === "ongoing")
    .where(p => !p.file.tags || [...p.file.tags].every(tag => !notTags.has(tag)))
    .sort(p => p.file.mtime, "desc")
    .limit(5);

const pending = pages
    .where(p => p.status === "pending" || !p.status)
    .where(p => !p.file.tags || [...p.file.tags].every(tag => !notTags.has(tag)))
    .limit(5);

const discover = pages
    .where(p => p.status === "completed")
    .where(p => !p.file.tags || [...p.file.tags].every(tag => !notTags.has(tag)))
    .sort(() => Math.random() - 0.5)
    .limit(5);

dv.table(["Recent", "Pending", "Discover"],
    Array.from({ length: 5 }, (_, i) => [
        recent[i] ? dv.fileLink(recent[i].file.path) : "",
        pending[i] ? dv.fileLink(pending[i].file.path) : "",
        discover[i] ? dv.fileLink(discover[i].file.path) : "",
    ])
);
```



