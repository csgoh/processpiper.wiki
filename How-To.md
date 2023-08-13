**Table of contents:**
- [HOW-TO Save Diagram in SVG](#how-to-save-diagram-in-svg)

<br/>

<a id="how-to-use-context-manager-syntax"></a>
## HOW TO: Save Diagram in Scalable Vector Graphics (SVG) format
To save diagram in SVG instead of the default PNG format, specify `painter_type` when creating ProcessMap. 

```python
with ProcessMap(
        "My Process", painter_type="SVG"
    ) as my_process_map:
   ...
   my_process_map.save("my_process.svg")
```