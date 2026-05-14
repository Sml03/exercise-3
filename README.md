# WordPress Performance Optimization – Exercise 3

### Solution
- Object caching
- Optimize WP_Query
- Remove unnecessary plugins

---

# Expected Performance Improvements

| Metric | Before | After |
|---|---|---|
| Homepage Size | 12.4 MB | 2.1 MB |
| HTTP Requests | 73 | 34 |
| LCP | 6.8s | 2.3s |
| TBT | 1920ms | 250ms |
| CLS | 0.42 | 0.08 |

---

# Tools Used

- Google PageSpeed Insights
- GTmetrix
- Lighthouse
- Query Monitor
- Chrome DevTools

---

# Recommended Plugins

| Purpose | Plugin |
|---|---|
| Caching | WP Rocket |
| Image Optimization | ShortPixel |
| Object Cache | Redis Object Cache |
| Database Cleanup | WP-Optimize |
| CDN | Cloudflare |

---

# GitHub Setup

```bash
# Initialize repository
mkdir exercise-3
cd exercise-3

git init

git add .
git commit -m "Initial performance optimization project"

# Create GitHub repository named exercise-3
# Then connect remote

git remote add origin https://github.com/your-username/exercise-3.git

git branch -M main

git push -u origin main
