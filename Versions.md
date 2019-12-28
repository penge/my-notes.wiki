### Table

```
COMMIT    VERSION   NOTES STORAGE
=====================================

dd9c364   2.1       sync.notes: array
64a7d2a   2.0.2     sync.notes: array
7c9940e   2.0.1     sync.notes: array
dd11009   2.0       sync.notes: array

bef71fd   1.4       sync.value: string
c4af8a7   1.3       sync.value: string
48e6e40   1.2       sync.value: string

1328eb3   1.1.1     sync.newtab: string
baa5bc5   1.1       sync.newtab: string
508f211   1.0       sync.newtab: string
```

### Checkout

```
git checkout <VERSION_OR_COMMIT>
```

### Console

```
chrome.storage.sync.get(["notes"], sync => console.log(sync.notes));

chrome.storage.sync.get(["value"], sync => console.log(sync.value));

chrome.storage.sync.get(["newtab"], sync => console.log(sync.newtab));
```
