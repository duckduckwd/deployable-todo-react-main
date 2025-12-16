# Todo React Frontend

A modern React frontend application for managing todos, built with Vite, React Router, and Bootstrap. Features full CRUD operations with comprehensive testing and coverage reporting.

An online version of this application can be seen at <https://genuine-rabanadas-477244.netlify.app/> and is supported by the repository [deployable-todo-node-main](https://github.com/duckduckwd/deployable-todo-node-main) application (accessed online at <https://todo-backend-service-t42g.onrender.com/>).

## 🚀 Quick Start

### Prerequisites

- Node.js (v16+)
- npm
- Todo API Backend running on port 4000

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd deployable-todo-react-main

# Install dependencies
npm install

# Start development server
npm run dev
```

The application will be available at `http://localhost:5173`

## 🛠️ Tech Stack

- **Framework**: React 18 with Vite
- **Routing**: React Router DOM v6
- **Styling**: Bootstrap 5
- **HTTP Client**: Axios
- **Testing**: Vitest + React Testing Library
- **Coverage**: Istanbul
- **Linting**: ESLint

## ✨ Features

- **View Todos**: Display all todos with status indicators
- **Add Todos**: Create new todos with validation
- **Edit Todos**: Update existing todo descriptions and completion status
- **Responsive Design**: Bootstrap-powered responsive UI
- **Error Handling**: User-friendly error messages and modals
- **Real-time Updates**: Automatic refresh after CRUD operations

## 📱 Pages & Routes

| Route | Component | Description |
|-------|-----------|-------------|
| `/` | AllTodos | View all todos |
| `/add` | AddEditTodo | Create new todo |
| `/edit/:id` | AddEditTodo | Edit existing todo |

## 🧪 Testing

```bash
# Run all tests
npm test

# Run tests with coverage
npm run coverage

# Run tests in watch mode
npm run test -- --watch
```

Test coverage includes:

- Component rendering
- User interactions
- API service calls
- Error handling
- Snapshot testing

## 📁 Project Structure

```text
src/
├── Components/
│   ├── css/           # Stylesheets and fonts
│   ├── images/        # Static images
│   ├── utils/         # Utility components and models
│   ├── AddEditTodo.jsx    # Add/Edit todo form
│   ├── AllTodos.jsx       # Todo list display
│   ├── Footer.jsx         # App footer
│   ├── Header.jsx         # App header
│   ├── Todo.jsx           # Individual todo item
│   └── TodoForm.jsx       # Reusable todo form
├── services/
│   └── todosdata.service.js  # API service layer
├── App.jsx            # Main app component
└── main.jsx          # App entry point
```

## 🔧 Scripts

- `npm run dev` - Start development server with hot reload
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm test` - Run test suite
- `npm run coverage` - Generate coverage report
- `npm run lint` - Run ESLint

## 🌐 Environment Variables

### Development (.env.development)

```env
VITE_APP_TODOSURL=http://localhost:4000
```

### Production (.env.production)

```env
VITE_APP_TODOSURL=https://your-api-domain.com
```

### Testing (.env.testing)

```env
VITE_APP_TODOSURL=http://localhost:4000
```

## 🔌 API Integration

The app connects to a REST API with the following endpoints:

- `GET /` - Fetch all todos
- `POST /` - Create new todo
- `PUT /:id` - Update existing todo

### Todo Data Model

```javascript
{
  _id: String,
  todoDescription: String,
  todoDateCreated: Date,
  todoCompleted: Boolean
}
```

## 🎨 UI Components

- **Header**: App branding and navigation
- **AllTodos**: Todo list with add/edit actions
- **AddEditTodo**: Form for creating/updating todos
- **Todo**: Individual todo item display
- **TodoForm**: Reusable form component
- **InfoModal**: Error/success message modal
- **Footer**: App footer information

## 🚀 Deployment

```bash
# Build for production
npm run build

# Preview production build
npm run preview
```

The `dist/` folder contains the production-ready static files.

## 📄 License

ISC License
