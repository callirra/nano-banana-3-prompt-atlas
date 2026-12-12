# Nano Banana 3 · field guide

[English index](../README.md) · [中文目录](../README-zh.md) · [Parameter schemas](https://github.com/callirra/skill/blob/main/references/models.json)

## Draft one decision at a time

| Intent | Change | Keep fixed |
| --- | --- | --- |
| Make type legible | Shorten the title to two words. Put both in quotation marks. | Paper, type placement and palette |
| Get a wider shot | Move from 3:2 to 16:9. Describe what enters the new edges. | Subject scale and vanishing point |
| Repair one object | Specify a boundary such as the area inside a rim. | The scratch on the rim and the shadow below it |
| Transfer a pattern | Assign the base photo to reference 1 and the textile to reference 2. | Seams, silhouette, pose and folds |
| Build a three-object scene | Give each reference one role. Name the surface that receives the shadows. | Camera height and light direction |

## A useful three-pass exercise

1. Open [Last Ferry](../showcase/001-last-ferry/) at 1K. Check the diagonal, the empty area and the order in which your eye reads the title and boat.
2. For a second version, change only the wake. Ask for three parallel strokes that end exactly beneath the last letter of “FERRY”. Check whether they point back to the ferry.
3. Only then move to 4K. Check the exact lettering, the mast and the white edge along the hull. Try 8K if your delivery format benefits from more pixels. Every generation is a separate job. [Compare the current prices](https://callirra.com/credit-costs).

## Review an edit

In [The Chip Stays](../cases/093-enamel-handle/), control which photograph contributes each feature. Compare the result against the base at three points, the chip, the handle joint and the reflection. If a feature changes, crop the second reference to show just the finish and repeat the instruction naming what the first image owns. Use images you have permission to edit.

## Prepare an API request

Each folder has a `request.json`. Text briefs use `t2i`. Edits use `i2i` with one to three placeholders in order. Upload your files to your own account, replace those strings with the returned signed URLs and keep them private. The model supports up to seven references when offered in your live catalog.

```sh
callirra models --model nano-banana-3 --operation t2i
callirra quote image --body-file showcase/001-last-ferry/request.json
```

Use the [CLI setup guide](https://github.com/callirra/cli). The command below creates a paid job. Preserve its request ID and change it for the next new design.

```sh
callirra gen image --body-file showcase/001-last-ferry/request.json --request-id ferry_poster_001 --out ferry.png
```

## 中文使用建议

先选画幅，再决定主体占比。想测试构图时只改镜头或留白，画幅稳定后再调整质感。需要准确文字时，把短句放在引号内，说明出现次数和位置，成图后逐字核对。

参考编辑按顺序上传素材。第一张决定构图和轮廓，第二张只提供纹理或颜色，第三张补充物件。先写要保留的细节，再写允许改动的范围。检查物品接缝、反光、阴影方向和标记位置。

每份案例的 `request.json` 可用来报价。编辑案例需要替换示例地址。使用网页预填会带入画幅、模式和提示词，参考图由你选择。先在 1K 看构图，满意后再决定是否使用 4K 或 8K，费用以每次实时报价为准。
