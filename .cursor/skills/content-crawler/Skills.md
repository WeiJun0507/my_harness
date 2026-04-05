# 🧰 Grep Skills

A practical guide to using `grep` for searching, debugging, and analyzing logs/code efficiently.

---

## 📌 Overview

`grep` is a command-line tool for searching text using patterns (plain text or regex). It is widely used in development, DevOps, and debugging workflows.

---

## 🔍 Basic Usage

```bash
grep "keyword" file.txt
```

- Search for lines containing `"keyword"`

```bash
grep -i "keyword" file.txt
```

- Case-insensitive search

```bash
grep -w "word" file.txt
```

- Match exact word only

---

## 📁 Recursive Search

```bash
grep -r "keyword" .
```

- Search all files in current directory

```bash
grep -rn "keyword" .
```

- Include line numbers

```bash
grep -rl "keyword" .
```

- Show only filenames

---

## 🧾 Log Filtering

```bash
grep "ERROR" app.log
```

```bash
grep -E "ERROR|WARN" app.log
```

- Match multiple patterns (OR)

```bash
grep -v "DEBUG" app.log
```

- Exclude matches

```bash
grep "Exception" app.log | grep -v "Ignored"
```

- Combine filters

---

## 🧩 Regex Usage

```bash
grep -E "User[0-9]+" file.txt
```

- Match numbers

```bash
grep -E "^ERROR" log.txt
```

- Line starts with ERROR

```bash
grep -E "failed$" log.txt
```

- Line ends with "failed"

```bash
grep -E "a.*b" file.txt
```

- Match anything between `a` and `b`

---

## 🔎 Context Viewing

```bash
grep -A 3 "ERROR" log.txt
```

- Show 3 lines after match

```bash
grep -B 3 "ERROR" log.txt
```

- Show 3 lines before match

```bash
grep -C 3 "ERROR" log.txt
```

- Show 3 lines before and after

---

## 📊 Counting

```bash
grep -c "ERROR" log.txt
```

- Count occurrences

```bash
grep "ERROR" log.txt | wc -l
```

- Alternative count

---

## 🔗 Combining with Other Commands

### Find + Grep

```bash
find . -name "*.kt" -exec grep -n "ViewModel" {} +
```

### Grep + Sort + Unique

```bash
grep "API" log.txt | sort | uniq
```

### Live Log Monitoring

```bash
tail -f app.log | grep "ERROR"
```

---

## 🧪 Code Search Examples

```bash
grep -rn "getUserProfile" .
```

```bash
grep -rn "TODO" .
```

```bash
grep -r "class .*ViewModel" .
```

---

## ⚙️ Performance Optimization

```bash
grep -r --exclude-dir=build "keyword" .
```

```bash
grep -r --include="*.kt" "keyword" .
```

- Avoid scanning unnecessary directories (e.g., `build/`, `.gradle/`)

---

## 🎯 Real-World Use Cases

### Android Debugging

```bash
adb logcat | grep "ActivityManager"
```

```bash
adb logcat | grep -E "Crash|Exception"
```

---

### System / AAOS Debugging

```bash
adb logcat | grep "SurfaceFlinger"
```

```bash
adb logcat | grep "WindowManager"
```

---

### Backend Debugging

```bash
grep "500" server.log
```

```bash
grep -E "timeout|failed|error" server.log
```

---

## 💡 Advanced Tips

```bash
grep --color=auto "keyword" file.txt
```

- Highlight matches

```bash
grep -o "ERROR[0-9]*" log.txt
```

- Show only matched part

```bash
grep -vc "ERROR" log.txt
```

- Count non-matching lines

---

## 🧠 Mental Model

> `grep` = real-time text filtering engine

Use it for:

- Debugging logs
- Searching code
- Filtering pipelines
- Monitoring live systems

---

## 🚀 Next Steps

- Learn `ripgrep (rg)` for faster searches
- Master regex for complex filtering
- Combine with tools like `awk`, `sed`, `jq`
