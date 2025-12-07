# GTA Stats (Jenkins One-At-A-Time)

This tool reads an XML file containing `<stat Name="...">` entries, extracts each stat name, converts it to uppercase, and generates a Jenkins One-At-A-Time hash for each value.  
All processed results are saved to `output.txt`.

---

## Features

- Reads and parses `mpstatssetup.xml`
- Extracts all `Name="..."` values inside `<stat>` tags
- Converts names to uppercase
- Generates a Jenkins One-at-a-Time (JOAAT) hash
- Outputs formatted results to `output.txt`
