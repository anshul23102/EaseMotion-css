# Glassmorphism Dashboard Card Component

A modern frosted glass effect dashboard card with animated gradient borders and smooth hover animations.

## Features

- **Glassmorphism Effect**: Frosted glass appearance using backdrop-filter blur
- **Animated Gradient Border**: Dynamic border animation with gradient direction changes
- **Shimmer Animation**: Subtle light reflection across the card surface
- **Responsive Grid**: Auto-fitting columns that adapt to screen size
- **Smooth Hover Effects**: Elevation and opacity changes on interaction
- **Accessibility**: Respects prefers-reduced-motion preferences
- **Performance**: GPU-accelerated animations with backdrop-filter

## Technical Details

### Key CSS Properties
- `backdrop-filter: blur(10px)` - Creates frosted glass effect
- `background: rgba(255, 255, 255, 0.1)` - Translucent background
- `box-shadow: 0 8px 32px 0 rgba(31, 38, 135, 0.37)` - Glassmorphism shadow
- Animated gradient borders with `mask-composite: exclude`

### Animation System
- **Shimmer**: 3s continuous light reflection from left to right
- **Gradient Border**: 3s animation with direction change (135deg → 225deg)
- **Hover Transform**: translateY(-5px) for elevation effect

## Files

- `demo.html` - 4-card dashboard demo with stats
- `style.css` - Complete styling with animations
- `README.md` - Documentation

## Browser Support

- Chrome 76+: Full support
- Firefox 68+: Full support
- Safari 15+: Full support (backdrop-filter support)
- Edge 79+: Full support

## Customization

### Change Blur Amount
```css
backdrop-filter: blur(15px); /* Increase from 10px */
```

### Adjust Animation Speed
```css
animation: shimmer 5s infinite; /* Slower at 5s */
```

### Modify Colors
```css
background: rgba(255, 255, 255, 0.15); /* More opaque */
```
