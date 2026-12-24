# 固定照片

当前 32 张固定照片保存在这里，清单在 `src/memories.js`：

```js
{
  slot: 0,
  src: '/photos/memory-22.jpg',
  thumb: '/photos/thumbs/memory-22.jpg',
  date: '2022-11-17', // 可省略
  caption: '莲花山的椅子好舒服',
}
```

- 原图放在本目录，小相框使用的缩略图放在 `thumbs/`。
- `slot` 从 0 到 39，最多 40 个。
- 拍摄日期填 `YYYY-MM-DD`，可省略；没有日期时拍立得下方不显示日期。
- 照片数量、说明和日期调整后，运行 `npm run build`。
- 原图请放浏览器能直接显示的 JPG / PNG / WebP；HEIC 自动转换只发生在页面上传时，固定照片请先转成 JPG。
