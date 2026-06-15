# Qskill-task-3
TASK 3
# Matrix Operations Tool

<p align="center">
  <strong>Pure JavaScript linear algebra calculator for addition, subtraction, multiplication, transpose, and determinants</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-18.x-%2361DAFB?style=for-the-badge" alt="React">
  <img src="https://img.shields.io/badge/JavaScript-ES6+-%23F7DF1E?style=for-the-badge" alt="JavaScript">
  <img src="https://img.shields.io/badge/Browser-Based-No%20Server-%2300ffc8?style=for-the-badge" alt="Browser-Based">
</p>

---

## 📖 Overview

A **browser-based matrix calculator** built with React that performs fundamental linear algebra operations without any external dependencies like NumPy. All computation runs entirely in the browser using pure JavaScript implementations of matrix mathematics.

### Key Features

| Feature | Description |
|---------|-------------|
| **Matrix Addition** | Add two matrices with identical dimensions |
| **Matrix Subtraction** | Subtract matrix B from matrix A |
| **Matrix Multiplication** | Multiply matrices (cols(A) must = rows(B)) |
| **Transpose** | Get transpose of matrix A or B (Aᵀ, Bᵀ) |
| **Determinant** | Calculate det(A) or det(B) for square matrices |
| **Dynamic sizing** | Support for 2×2, 3×3, 4×4, and 5×5 matrices |
| **Random fill** | Auto-generate matrices with random values |
| **Real-time validation** | Instant feedback for non-numeric inputs |

---

## 🚀 Quick Start

### Prerequisites

- Node.js 16+ or higher
- npm or yarn package manager

### Installation

```bash
# Clone the repository
git clone <your-repo-url>
cd matrix-operations-tool

# Install dependencies
npm install

# Start the development server
npm start
```

The app will be available at `http://localhost:3000`

### Build for Production

```bash
npm run build
```

---

## 🎯 How to Use

### 1. Set Matrix Dimensions
- Choose rows and columns for **Matrix A** (2-5)
- Choose rows and columns for **Matrix B** (2-5)
- Use the **Random** button to auto-fill values
- Use **Clear** to reset matrices

### 2. Select Operation
Click one of the operation buttons:
- **A + B** — Addition (requires identical dimensions)
- **A − B** — Subtraction (requires identical dimensions)
- **A × B** — Multiplication (requires cols(A) = rows(B))
- **Aᵀ** — Transpose of A
- **Bᵀ** — Transpose of B
- **det(A)** — Determinant of A (requires square matrix)
- **det(B)** — Determinant of B (requires square matrix)

### 3. Compute
Click the **"Compute"** button to calculate the result.

### 4. View Results
- **Matrix results** display in a grid with dimensions
- **Scalar results** (determinants) show as large numbers
- Result metadata includes dimensions, element count, and square status

---

## 🏗️ Architecture

### Component Structure
### Matrix Math Functions

All operations implemented in pure JavaScript:

| Function | Purpose |
|----------|---------|
| `add(A, B)` | Matrix addition |
| `sub(A, B)` | Matrix subtraction |
| `mul(A, B)` | Matrix multiplication (O(n × m × p)) |
| `transpose(A)` | Matrix transpose |
| `det(M)` | Determinant (recursive, for n×n) |

### Color Palette

```css
ACCENT  = "#00ffc8"  /* Primary teal */
BG      = "#0a0e17"  /* Dark background */
SURFACE = "#111827"  /* Card background */
BORDER  = "#1e293b"  /* Border color */
MUTED   = "#4b5563"  /* Secondary text */
TEXT    = "#e2e8f0"  /* Primary text */
```

---
## 📁 Project Structure

---

## 🔧 Technical Details

### Dependencies

```json
{
  "react": "^18.x.x",
  "react-dom": "^18.x.x"
}
```

*No external math libraries — pure JavaScript only*

### Browser Compatibility

- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+

### Performance

- Determinant calculation uses recursive minor expansion (suitable for matrices up to 5×5)
- Matrix multiplication uses standard O(n × m × p) algorithm
- All operations are synchronous and run in the main thread

---

## 🎨 Design Features

- **Dark theme** with teal accent colors
- **Monospace fonts** for mathematical precision
- **Responsive grid** for matrices of any size
- **SVG brackets** that scale with matrix rows
- **Interactive states** for buttons (hover, active)
- **Error alerts** with clear messaging

---

## 🧪 Testing

```bash
# Run tests (if configured)
npm test

# Linting
npm run lint
```

### Manual Testing Checklist

- ✅ Add two 3×3 matrices with identical dimensions
- ✅ Attempt addition with mismatched dimensions (should error)
- ✅ Multiply 2×3 and 3×2 matrices (should work)
- ✅ Multiply incompatible matrices (should error)
- ✅ Calculate determinant of 2×2 and 3×3 square matrices
- ✅ Attempt determinant on non-square matrix (should error)
- ✅ Transpose matrices of various sizes
- ✅ Use Random and Clear buttons
- ✅ Change matrix dimensions dynamically

---

## 🐛 Known Limitations

| Limitation | Impact |
|------------|--------|
| Determinant recursion depth | Performance degrades for matrices > 5×5 |
| No matrix inversion | Not implemented in current version |
| No eigenvalue calculation | Not implemented in current version |
| Single-threaded | Large matrices may block UI briefly |

---

## 📝 License

MIT License — see [LICENSE](LICENSE) for details

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-feature`)
3. Commit your changes (`git commit -am 'Add new feature'`)
4. Push to the branch (`git push origin feature/new-feature`)
5. Open a Pull Request

### Code Style

- Use ES6+ syntax
- Functional components with hooks
- No external math libraries
- Comment complex algorithms

---

## 🙏 Acknowledgments

Built with:
- **React** — UI framework
- **Pure JavaScript** — All matrix mathematics
- **SVG** — Dynamic matrix brackets

---

## 📞 Contact

Got questions or want to contribute? Open an issue or submit a PR!

---

<p align="center">
  <strong>All computation runs in the browser — no server, no NumPy, pure JS linear algebra.</strong>
</p>
