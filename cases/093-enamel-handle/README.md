[← 092](../../cases/092-patch-pocket/)  ·  [Index](../../README.md)  ·  [中文目录](../../README-zh.md)  ·  [094 →](../../cases/094-portrait-studio/)

# 093 · The Chip Stays

**保留搪瓷杯口的缺损**  ·  Reference fidelity  ·  Edit with 2 references  ·  1:1  ·  1K draft

[Open in Nano Banana 3 ↗](https://callirra.com/ai-image-generator?model=nano-banana-3&operation=i2i&aspect_ratio=1%3A1&resolution=1K&prompt=Use+image+1+as+the+base+photo+of+a+worn+enamel+mug.+Use+image+2+only+as+a+sample+of+the+blue+tile+for+its+new+tabletop.+Replace+the+surface+beneath+the+mug%2C+keeping+the+handle+opening%2C+chipped+rim%2C+camera+angle+and+every+painted+mark+from+image+1.+Run+the+grout+lines+behind+the+base+in+perspective.+Rebuild+the+narrow+contact+shadow+and+add+a+trace+of+blue+bounce+under+the+lip.&utm_source=github&utm_medium=atlas&utm_campaign=nano3&utm_content=enamel-handle)  ·  [中文预填 ↗](https://callirra.com/zh/ai-image-generator?model=nano-banana-3&operation=i2i&aspect_ratio=1%3A1&resolution=1K&prompt=%E4%BB%A5%E5%9B%BE+1+%E7%9A%84%E6%97%A7%E6%90%AA%E7%93%B7%E6%9D%AF%E7%85%A7%E7%89%87%E4%B8%BA%E5%BA%95%E5%9B%BE%EF%BC%8C%E5%8F%AA%E5%8F%96%E5%9B%BE+2+%E7%9A%84%E8%93%9D%E7%93%B7%E7%A0%96%E4%BD%9C%E4%B8%BA%E6%96%B0%E6%A1%8C%E9%9D%A2%E6%9D%90%E8%B4%A8%E3%80%82%E6%9B%BF%E6%8D%A2%E6%9D%AF%E5%AD%90%E4%B8%8B%E6%96%B9%E7%9A%84%E5%8F%B0%E9%9D%A2%EF%BC%8C%E4%BF%9D%E7%95%99%E5%9B%BE+1+%E7%9A%84%E6%9D%AF%E6%9F%84%E5%86%85%E8%BD%AE%E5%BB%93%E3%80%81%E6%9D%AF%E5%8F%A3%E7%BC%BA%E6%8D%9F%E3%80%81%E6%8B%8D%E6%91%84%E8%A7%92%E5%BA%A6%E5%92%8C%E5%85%A8%E9%83%A8%E5%BD%A9%E7%BB%98%E7%BB%86%E8%8A%82%E3%80%82%E7%A0%96%E7%BC%9D%E6%8C%89%E9%80%8F%E8%A7%86%E5%BB%B6%E4%BC%B8%EF%BC%8C%E5%9C%A8%E6%9D%AF%E5%BA%95%E5%A4%84%E8%A2%AB%E9%81%AE%E6%8C%A1%E3%80%82%E9%87%8D%E5%BB%BA%E6%9D%AF%E5%BA%95%E4%B8%80%E5%9C%88%E7%AA%84%E7%AA%84%E7%9A%84%E6%8E%A5%E8%A7%A6%E9%98%B4%E5%BD%B1%EF%BC%8C%E5%9C%A8%E6%9D%AF%E6%B2%BF%E4%B8%8B%E6%96%B9%E6%B7%BB%E4%B8%80%E7%82%B9%E8%93%9D%E8%89%B2%E5%8F%8D%E5%85%89%E3%80%82&utm_source=github&utm_medium=atlas&utm_campaign=nano3&utm_content=enamel-handle)

Upload 2 reference images in the order described, then replace each placeholder in the API example. 按文中顺序上传 2 张参考图，再替换请求示例中的地址。

## Prompt

```text
Use image 1 as the base photo of a worn enamel mug. Use image 2 only as a sample of the blue tile for its new tabletop. Replace the surface beneath the mug, keeping the handle opening, chipped rim, camera angle and every painted mark from image 1. Run the grout lines behind the base in perspective. Rebuild the narrow contact shadow and add a trace of blue bounce under the lip.
```

**Try this**  Crop the tile sample to a single grout intersection so the reference contributes scale without introducing props.

## 中文提示词

```text
以图 1 的旧搪瓷杯照片为底图，只取图 2 的蓝瓷砖作为新桌面材质。替换杯子下方的台面，保留图 1 的杯柄内轮廓、杯口缺损、拍摄角度和全部彩绘细节。砖缝按透视延伸，在杯底处被遮挡。重建杯底一圈窄窄的接触阴影，在杯沿下方添一点蓝色反光。
```

**调整技巧**  把瓷砖参考图裁到只留一个砖缝交点，既交代尺度，也避免带入杂物。

[English text](prompt.txt) · [中文文本](prompt.zh.txt) · [API request](request.json) · [How to quote a job](../../docs/field-guide.md)
