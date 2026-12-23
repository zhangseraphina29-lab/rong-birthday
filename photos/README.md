# 放固定照片的位置

把要永久挂上圣诞树的照片放在这个目录里，然后在 `src/config.js` 的 `seedPhotos` 中填写：

```js
seedPhotos: [
  { slot: 0, src: '/photos/我们的合照.jpg', caption: '那天的风很温柔' },
],
```

建议竖图（4:5 或更长一些）。`slot` 从 0 到 39，最多 40 个。

这里的默认照片会直接作为图片地址加载，请放 JPG / PNG / WebP；HEIC 请先转成 JPG（页面上传 HEIC 时会自动转换）。
