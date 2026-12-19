# Family Photos Folder

Place your wedding / family photos (`.webp`, `.jpg`, or `.png`) inside this folder and reference them in `index.html` inside the `PHOTOS` array:

```js
const PHOTOS = [
  { src: 'photos/1.webp', cap: 'Engagement ceremony' },
  { src: 'photos/2.webp', cap: 'Family moments' }
];
```

> When `PHOTOS` is empty (`[]`), the invitation automatically displays 8 decorative placeholder frames in both the fanned photo stack and the album gallery so the section continues to work out of the box.
