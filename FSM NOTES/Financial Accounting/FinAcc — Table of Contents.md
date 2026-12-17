
```dataviewjs
const currentFile = dv.current().file.path;
const currentFolder = dv.current().file.folder;

const pages = dv.pages(`"${currentFolder}"`)
    .where(p => p.file.path !== currentFile)
    .sort(p => p.file.name);

for (const page of pages) {
    const file = app.vault.getAbstractFileByPath(page.file.path);
    if (!file) continue;

    const cache = app.metadataCache.getFileCache(file);
    if (!cache?.headings?.length) continue;

    dv.header(2, page.file.link);

    for (const heading of cache.headings) {
        const indent = "　".repeat(Math.max(0, heading.level - 1));

        const link = dv.fileLink(
            page.file.path,
            false,
            heading.heading
        );

        dv.paragraph(`${indent}↳ ${link}`);
    }
}
```
