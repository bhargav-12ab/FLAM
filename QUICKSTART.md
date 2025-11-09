# 🚀 Quick Start Guide

## Installation & Setup

### 1. Install Dependencies
```bash
npm install
```

### 2. Start Development Server
```bash
npm run dev
```

### 3. Open Dashboard
Navigate to: **http://localhost:3000**

The app will automatically redirect to `/dashboard`

## Using the Dashboard

### Starting Real-Time Data
1. Click the green **"▶ Start Stream"** button in the header
2. Watch real-time data update every 100ms
3. Click **"⏸ Stop Stream"** to pause updates

### Exploring Charts
- **Top-Left**: CPU Usage (Line Chart) - Blue line with shaded area
- **Top-Right**: Memory Usage (Bar Chart) - Bar visualization
- **Bottom-Left**: Network Activity (Scatter Plot) - Distributed points
- **Bottom-Right**: Disk I/O (Heatmap) - Color intensity mapping

### Using Controls

**Filter Panel** (Top-left sidebar):
- Adjust Min/Max value ranges
- Toggle metric categories on/off
- Click "Reset Filters" to clear

**Time Range Selector** (Top sidebar):
- Select preset time windows
- Choose data aggregation period
- Click "Clear Selection" for full dataset

**Performance Monitor** (Top-left):
- View real-time FPS (target: 60)
- Monitor memory usage in MB
- See render and processing times
- Track dropped frames

**Data Table** (Bottom):
- Scroll through aggregated data
- Virtual scrolling handles 10,000+ items smoothly
- View Category, Value, and Timestamp

## Performance Targets

| Metric | Status |
|--------|--------|
| 60 FPS with 10,000+ points | ✅ |
| <100ms interaction response | ✅ |
| Stable memory usage | ✅ |
| <500KB bundle size | ✅ |

## Building for Production

```bash
npm run build
npm start
```

Your application will be optimized and ready for deployment.

## Browser Support

- Chrome/Chromium 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## Troubleshooting

**Dashboard not loading?**
- Clear browser cache (Ctrl+Shift+Delete)
- Restart dev server (Ctrl+C, then `npm run dev`)

**Charts not showing?**
- Wait for data to stream in (takes ~1-2 seconds)
- Check browser console for errors

**Performance issues?**
- Reduce data points: Edit `generateInitialDataset(5000)` in dashboard/page.tsx
- Close other browser tabs/applications
- Check FPS counter - should stay at 60

## Project Structure

```
src/
├── app/dashboard/page.tsx    # Main dashboard
├── components/               # React components
├── hooks/                    # Custom hooks
└── lib/                      # Utilities & types
```

## Key Files

- `src/lib/types.ts` - TypeScript interfaces
- `src/lib/dataGenerator.ts` - Realistic data simulation
- `src/lib/canvasUtils.ts` - Canvas rendering helpers
- `src/components/DashboardClient.tsx` - Main dashboard layout
- `PERFORMANCE.md` - Detailed optimization guide

## Next Steps

1. ✅ Run the dashboard
2. ✅ Observe 60 FPS performance
3. ✅ Review source code
4. ✅ Read PERFORMANCE.md for optimization details
5. ✅ Deploy to production

---

**Happy coding!** 🎉

For detailed technical documentation, see [PERFORMANCE.md](./PERFORMANCE.md)
