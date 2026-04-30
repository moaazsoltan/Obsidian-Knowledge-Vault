---
aliases: 58bf8c4a-2f69-40ca-bc62-88e83f468db9
modified: 2026-02-17 11:14:54
---
```css
.bouncing-box {
    align-self: flex-end;
    animation-duration: 0.7s;
    animation-fill-mode: forwards;
    transform-origin: bottom;
}

.bounce-2-effect:hover {
    animation-name: bounce-2-effect;
    animation-timing-function: ease-out;
    animation-iteration-count: 1;
}

@keyframes bounce-2-effect {
    0%   { transform: translateY(0); }
    30%  { transform: translateY(-50px); }
    50%  { transform: translateY(0); }
    70%  { transform: translateY(-25px); }
    100% { transform: translateY(0); }
}
```
