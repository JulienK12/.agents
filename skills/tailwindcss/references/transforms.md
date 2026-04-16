---
name: transforms
description: Transform utilities — translate, rotate, scale, skew, GPU acceleration, 3D transforms
---

# Transforms

## Translate

```html
<!-- Spacing scale -->
<div class="translate-x-4">Right 4 units</div>
<div class="-translate-y-6">Up 6 units</div>

<!-- Percentage (relative to element size) -->
<div class="translate-x-1/2">50% right</div>
<div class="-translate-y-full">100% up</div>

<!-- Centering pattern -->
<div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2">Centered</div>

<!-- Z-axis (3D, requires transform-3d on parent) -->
<div class="transform-3d">
  <div class="translate-z-4">Forward</div>
</div>
```

## Rotate

```html
<div class="rotate-45">45 degrees</div>
<div class="-rotate-90">-90 degrees</div>
<div class="rotate-none">Remove rotation</div>

<!-- 3D rotation -->
<div class="rotate-x-50 rotate-y-30">3D rotation</div>
```

## Scale

```html
<div class="scale-75">75%</div>
<div class="scale-150">150%</div>
<div class="-scale-x-100">Mirrored horizontally</div>
<div class="scale-none">Remove scaling</div>

<!-- Hover pattern -->
<div class="scale-95 hover:scale-100 transition-transform">Grows on hover</div>
```

## Skew

```html
<div class="skew-x-12">Horizontal skew</div>
<div class="-skew-y-3">Negative vertical skew</div>
```

## GPU Acceleration

```html
<div class="scale-150 transform-gpu">GPU-accelerated (better for animations)</div>
<div class="transform-cpu">Force CPU rendering</div>
<div class="transform-none">Remove all transforms</div>
```

## Key Points

- Negative values: prefix with dash (`-rotate-45`, `-translate-x-4`)
- `rotate-none`, `scale-none`, `transform-none` to remove transforms (v4 change from v3 `transform-none` for all)
- `transform-gpu` for animation performance
- 3D: `rotate-x-*`, `rotate-y-*`, `translate-z-*` (needs `transform-3d` parent)
- Centering: `absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2`

<!--
Source references:
- https://tailwindcss.com/docs/translate
- https://tailwindcss.com/docs/rotate
- https://tailwindcss.com/docs/scale
- https://tailwindcss.com/docs/skew
- https://tailwindcss.com/docs/transform
-->
