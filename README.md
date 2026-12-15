# CSS for Images: object-fit, aspect-ratio and Responsive Photos 🖼️

![CSS for Images: object-fit, aspect-ratio and Responsive Photos](cover.png)

> Stop stretched photos and layout shifts: max-width, object-fit, aspect-ratio, srcset, the picture tag and responsive video.

📖 Read on the blog: [blog.zimin.dev/css-images-object-fit-aspect-ratio-responsive](https://blog.zimin.dev/css-images-object-fit-aspect-ratio-responsive/)

▶️ Live demo: [zimindev.github.io/blog-css-images-media](https://zimindev.github.io/blog-css-images-media/)

Hi, friends! Stretched photos, jumping text during loading, a 4 MB picture on a phone: three typical image problems. Each one has a simple solution.

## Start with the base rule

```css
img,
video {
  display: block;
  max-width: 100%;
  height: auto;
}
```

An image will never go beyond its container and will keep its proportions. `display: block` removes the small gap under the picture.

## object-fit: photos without distortion

```html
<div class="photos">
  <figure><img class="photo fill" src="photo.svg" alt="Mountains"><figcaption>fill (default)</figcaption></figure>
  <figure><img class="photo cover" src="photo.svg" alt="Mountains"><figcaption>cover</figcaption></figure>
  <figure><img class="photo contain" src="photo.svg" alt="Mountains"><figcaption>contain</figcaption></figure>
</div>
```

```css
.photos {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
}

figure { margin: 0; }

.photo {
  display: block;
  width: 100%;
  height: 240px;
  background: #30363d;
  border-radius: 12px;
}

.fill    { object-fit: fill; }     /* stretches */
.cover   { object-fit: cover; }    /* fills the area, crops the rest */
.contain { object-fit: contain; }  /* shows everything, leaves space */
```

With `cover` you can choose which part stays visible: `object-position: center top` is good for portraits.

## aspect-ratio: cards of the same shape

```css
.card img {
  width: 100%;
  aspect-ratio: 16 / 9;
  object-fit: cover;
}
```

## No jumping during loading

Always write `width` and `height` in HTML. The browser calculates the proportions from them and reserves the space before the file arrives:

```html
<img src="cat.webp" width="1200" height="800" alt="A ginger cat on a window sill">
```

## A small file for a small screen

```html
<img
  src="photo-800.webp"
  srcset="photo-400.webp 400w, photo-800.webp 800w, photo-1600.webp 1600w"
  sizes="(max-width: 600px) 100vw, 600px"
  width="1600" height="1067"
  alt="Mountains at sunset"
  loading="lazy">
```

The browser chooses the file itself. Do not put `loading="lazy"` on the main image of the first screen: it will appear later than it could.

## Different crops: picture

```html
<picture>
  <source media="(max-width: 600px)" srcset="hero-vertical.webp">
  <img src="hero-wide.webp" width="1600" height="600" alt="Our team">
</picture>
```

## Responsive YouTube video

```css
.video iframe {
  display: block;
  width: 100%;
  height: auto;
  aspect-ratio: 16 / 9;
  border: 0;
}
```

Read more: [object-fit](https://developer.mozilla.org/en-US/docs/Web/CSS/object-fit) and [Responsive images](https://developer.mozilla.org/en-US/docs/Web/HTML/Guides/Responsive_images) on MDN.

## Code examples

The demo is in `index.html` and `style.css`. All snippets from the article as separate files:

- [01-start-with-the-base-rule.css](examples/01-start-with-the-base-rule.css)
- [02-object-fit-photos-without-distortion.html](examples/02-object-fit-photos-without-distortion.html)
- [03-object-fit-photos-without-distortion.css](examples/03-object-fit-photos-without-distortion.css)
- [04-aspect-ratio-cards-of-the-same-shape.css](examples/04-aspect-ratio-cards-of-the-same-shape.css)
- [05-no-jumping-during-loading.html](examples/05-no-jumping-during-loading.html)
- [06-a-small-file-for-a-small-screen.html](examples/06-a-small-file-for-a-small-screen.html)
- [07-different-crops-picture.html](examples/07-different-crops-picture.html)
- [08-responsive-youtube-video.css](examples/08-responsive-youtube-video.css)

---

Author: [Sasha Zimin](https://zimin.dev) · Blog: [blog.zimin.dev](https://blog.zimin.dev)
