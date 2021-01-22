```gv
strict digraph calls {
  "#20685 Add I2P support using I2P SAM"
  -> "#20788 net: add RAII socket..."
  [xlabel="depends on"];

  "#19203 net: Add regression fuzz harness for CVE-2017-18350..."
  -> "#20788 net: add RAII socket..."
  [xlabel="depends on"];
}
```