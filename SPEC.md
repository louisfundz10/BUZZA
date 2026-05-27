# BlenderBuddy - 3D Character Creator & Animator

## Concept & Vision

BlenderBuddy is a mobile-first web app that empowers creators to design custom 3D characters and basic animations directly from their smartphone. The app feels like a creative sketchpad — playful yet powerful — with touch-optimized controls that make 3D character creation accessible to everyone. Characters can be exported as Blender Python scripts, allowing seamless integration into professional workflows.

The personality is **friendly and empowering**: think of it as the "Figma for 3D characters" — intuitive enough for beginners but with enough depth to create meaningful assets.

## Design Language

### Aesthetic Direction
Inspired by modern creative tools like Figma and Procreate — clean, spacious interfaces with subtle depth through shadows and glass-morphism effects. Dark mode primary with vibrant accent colors that pop against the neutral canvas.

### Color Palette
- **Background**: `#0f0f14` (deep charcoal)
- **Surface**: `#1a1a24` (elevated panels)
- **Surface Highlight**: `#252532` (cards, controls)
- **Primary**: `#6366f1` (indigo - main actions)
- **Secondary**: `#8b5cf6` (violet - accents)
- **Accent**: `#22d3ee` (cyan - highlights, selections)
- **Success**: `#10b981` (emerald - confirmations)
- **Warning**: `#f59e0b` (amber - alerts)
- **Text Primary**: `#f1f5f9`
- **Text Secondary**: `#94a3b8`
- **Text Muted**: `#64748b`

### Typography
- **Primary Font**: Inter (Google Fonts) - clean, modern, excellent readability
- **Monospace**: JetBrains Mono - for technical values and export code
- Fallbacks: system-ui, -apple-system, sans-serif

### Spatial System
- Base unit: 4px
- Touch targets: minimum 44px (mobile accessibility)
- Spacing scale: 4, 8, 12, 16, 24, 32, 48, 64
- Border radius: 8px (small), 12px (medium), 16px (large), 24px (cards)

### Motion Philosophy
- Micro-interactions: 150ms ease-out for button presses
- Panel transitions: 250ms ease-in-out for sliding panels
- 3D model rotation: smooth damping with 0.1 factor
- Timeline scrubbing: immediate response, no delay
- Success feedback: subtle pulse animation

### Visual Assets
- Icons: Lucide React (consistent stroke width, friendly aesthetic)
- 3D Rendering: React Three Fiber with procedural geometry
- No external images - all visuals generated via code/CSS

## Layout & Structure

### Mobile-First Architecture
The app uses a bottom navigation paradigm optimized for thumb reach:

```
┌─────────────────────────┐
│      Header/Toolbar     │  (48px)
├─────────────────────────┤
│                         │
│    3D Viewport          │  (Primary canvas - 60% height)
│    (touch to rotate)    │
│                         │
├─────────────────────────┤
│   Category Tabs         │  (48px)
│   [Body][Face][Clothes] │
├─────────────────────────┤
│                         │
│   Control Panel         │  (Scrollable - 30% height)
│   Sliders & Options     │
│                         │
├─────────────────────────┤
│   Bottom Nav            │  (56px)
│   [Create][Animate][Export] │
└─────────────────────────┘
```

### Responsive Strategy
- **< 640px (Mobile)**: Stacked layout, bottom nav, full-width controls
- **640px - 1024px (Tablet)**: Side-by-side viewport and controls
- **> 1024px (Desktop)**: Full editor layout with floating panels

### Page Structure
1. **Create Mode**: Character customization with live 3D preview
2. **Animate Mode**: Timeline-based pose/animation creation
3. **Export Mode**: Blender script generation and download

## Features & Interactions

### 1. Character Creation (Create Mode)
**Body Customization:**
- Gender preset: Male, Female, Neutral (affects default proportions)
- Height: 0.8x to 1.2x multiplier
- Body type: Slim, Athletic, Average, Stocky, Custom
- Limb proportions: Arm length, Leg length, Torso height

**Face Customization:**
- Skin tone: Gradient picker (wide range of realistic tones)
- Face shape: Round, Oval, Square, Heart, Custom
- Eye style: Size, shape, color, spacing
- Eyebrows: Thickness, shape, color
- Nose: Size, bridge style, nostril width
- Mouth: Lip size, smile curve
- Hair: Style (20+ options), color, length
- Accessories: None, Glasses, Earrings, Piercings

**Clothing:**
- Base layer: Shirt/Tank top selection
- Outer layer: Jacket, Hoodie, None
- Bottoms: Pants, Shorts, Skirt, None
- Footwear: Sneakers, Boots, Formal, None
- Colors: Primary and secondary color pickers

**Interactions:**
- Tap 3D model: Select body part to focus controls
- Drag on viewport: Rotate character (momentum-based)
- Pinch on viewport: Zoom in/out
- Double-tap: Reset view
- Sliders: Continuous update with haptic-style visual feedback
- Color pickers: Grid of preset colors + custom input

### 2. Animation (Animate Mode)
**Pose Creation:**
- Preset poses: T-pose, A-pose, Standing, Walking, Running, Sitting
- Bone manipulation: Select and rotate individual joints
- Mirror mode: Apply pose symmetrically

**Animation Timeline:**
- Keyframe system: Add poses at specific frames
- Playback controls: Play, Pause, Stop, Loop
- Frame rate: 12, 24, 30, 60 fps options
- Duration: 1-60 seconds
- Interpolation: Linear, Smooth, Hold between keyframes

**Timeline UI:**
- Horizontal scrollable timeline
- Draggable keyframe markers
- Current frame indicator
- Zoom in/out on timeline

### 3. Export (Export Mode)
**Blender Integration:**
- Export as Python script (.py) that Blender can run
- Generates complete mesh geometry with applied transforms
- Includes armature and animation data as keyframes
- Material definitions with colors (no external textures)
- Clean, well-commented code for learning purposes

**Export Options:**
- Include animation: Yes/No
- Mesh resolution: Low, Medium, High
- Rig type: Basic (for manual setup), Pre-rigged (add-on compatible)

**Export Flow:**
1. Tap "Generate Blender Script"
2. Preview code with syntax highlighting
3. Download as `.py` file
4. In Blender: Run script via Text Editor → Run Script

### State Handling
- **Empty state**: First launch shows animated mascot with "Create Your First Character" CTA
- **Loading state**: Skeleton loaders for 3D viewport with pulsing animation
- **Error state**: Toast notifications for failed operations with retry option
- **Persistence**: LocalStorage saves character data between sessions

## Component Inventory

### Header Bar
- Height: 48px
- Background: Surface color with bottom border
- Left: App logo + current mode
- Right: Settings gear icon
- States: Default only (static)

### 3D Viewport
- Canvas fills available space
- Dark gradient background (#0f0f14 to #1a1a24)
- Subtle grid floor for spatial reference
- Touch gesture indicators appear briefly on interaction
- States: Loading (skeleton), Active, Error (fallback message)

### Category Tabs
- Horizontal scrollable tab bar
- Active tab: Primary color underline + bold text
- Inactive: Text secondary color
- Touch target: Full tab area (min 44px height)
- States: Default, Active, Disabled (during export)

### Control Slider
- Height: 44px touch target
- Label above, value display right-aligned
- Track: 4px height, muted color
- Fill: Primary gradient
- Thumb: 24px circle, primary color, shadow
- States: Default, Active (larger thumb), Disabled (50% opacity)

### Color Picker Grid
- 8x4 grid of preset colors
- Custom color input field below
- Selected color: Cyan ring border
- Touch target: 40px squares with 4px gap

### Action Button
- Height: 48px, full-width or icon-only (44px)
- Background: Primary gradient
- Text: White, 16px semibold
- Icon: Left-aligned, 20px
- States: Default, Hover/Press (brightness +10%), Loading (spinner), Disabled (50% opacity)

### Bottom Navigation
- Height: 56px + safe area padding
- 3 items evenly distributed
- Icon + label stack
- Active: Primary color, scale 1.1
- Inactive: Text muted
- Background: Surface with top shadow

### Timeline
- Height: 80px
- Dark track with frame markers
- Keyframes: Diamond shapes, primary color
- Current position: Vertical line, cyan
- Scrubber: Draggable circle handle
- States: Empty, Playing, Paused

### Toast Notification
- Fixed position, bottom center
- Rounded pill shape
- Icon + message + optional action
- Auto-dismiss: 4 seconds
- Types: Success (green), Error (red), Info (blue)

## Technical Approach

### Framework & Libraries
- **React 19** with TypeScript
- **Vite** for build tooling
- **Tailwind CSS 4** for styling
- **@react-three/fiber** + **@react-three/drei** for 3D rendering
- **zustand** for state management (lightweight, mobile-friendly)
- **lucide-react** for icons

### Architecture
```
src/
├── App.tsx                 # Main app with mode routing
├── index.css              # Global styles + Tailwind
├── components/
│   ├── Viewport.tsx       # 3D canvas component
│   ├── Character.tsx      # Procedural 3D character
│   ├── Controls.tsx       # Sliders, pickers panel
│   ├── Timeline.tsx       # Animation timeline
│   ├── BottomNav.tsx      # Navigation bar
│   └── ui/               # Reusable UI components
├── store/
│   └── characterStore.ts  # Zustand state management
├── utils/
│   └── blenderExport.ts   # Python script generation
└── hooks/
    └── gestures.ts        # Touch gesture handling
```

### 3D Character System
- Procedural geometry using Three.js primitives and CSG operations
- Skeleton system with named bones for animation
- Mesh hierarchy for clothing layers
- Real-time parameter updates via React state

### Blender Export Format
Generated Python script structure:
```python
import bpy

# Clear existing objects
# Create armature with bones
# Create mesh geometry
# Apply materials
# Add keyframe animations
# Position in scene
```

### Performance Optimization
- Lazy load 3D components
- Debounce slider updates (16ms)
- Use instanced meshes for repeated elements
- Limit geometry complexity on mobile
- WebGL context preservation

### Data Persistence
- LocalStorage for character data (JSON serialized)
- Auto-save on every parameter change
- Export cache for generated scripts

### Touch Handling
- Custom gesture hooks for rotation/zoom
- Prevent default browser gestures
- Visual feedback for touch targets
- Momentum-based scrolling