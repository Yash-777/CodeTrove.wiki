
Gif Images: https://chatgpt.com/c/6aed9a41-b8b0-83ee-bffc-471551495322

```
github: 
https://yash-777.github.io/public/images/URL%20Anatomy_%20A%20Visual%20Guide.png  404 - There isn't a GitHub Pages site here.
https://yash-777.github.io/CodeTrove/public/images/URL%20Anatomy_%20A%20Visual%20Guide.png 404 - File not found
local: http://localhost:5173/public/images/URL%20Anatomy_%20A%20Visual%20Guide.png Working
```

```
add new tab for JSONL/NDJSON in the http://localhost:5173/#/build/tools/html-xml-json

JSON vs JSONL vs NDJSON

JSON - resi api's/config files/one doc structued data in multiple lines, need to load all at once and validate    
json.load(file.js)  10mb file loaded at once  load_all.py
[
  { key: val },
  { key: val },
  { key: val }
]
JOSNL - LOGS & AItraining ML datasets/ millions of records, loads each individual record as saperate json, if any fails the structure skip and move to next one
for line in f:              //stream.py - if any line broke/error skip that and move to next line
 rec = json.loads(line)
   process(rec)
  { key: val }\n
  { key: val }\n
  { key: val }
https://jsonlint.com/json-lines
https://jsonltools.com/jsonl-vs-ndjson

similar tools:
https://www.jsonlify.com/
https://jsonlines.org/validator/



Feature | JSONL (JSON Lines) | Standard JSON
-- | -- | --
Structure | One JSON object per line | Single root object or array
Streaming | ✅ Process line-by-line | ❌ Must parse entire file
Appending | ✅ Just add new lines | ❌ Must rewrite entire file
Error Handling | ✅ Skip corrupt lines | ❌ Entire file breaks
Best For | Logs, ML datasets, streams | Configuration files, APIs
```


```
HTTP Status Codes

similar to https://jsonlint.com/datasets/http-status-codes in json format sample inputs with dropdown sample options related 1XX/2XX/3XX/4XX/5XX/ALL as input and convert to JSONL/JSON similar/same UI of JOSN with all the options http://localhost:5173/#/build/tools/html-xml-json - create user-friendly options
```

```
github interactive
  gitmastery.me
```

```
tool:
  https://jsfiddle.net/vnkuZ/?utm_source=website&utm_medium=embed&utm_campaign=vnkuZ
```