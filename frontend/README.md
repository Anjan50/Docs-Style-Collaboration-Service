# Collaborative Editor Frontend

React-based frontend application for the Real-Time Collaborative Document Editor.

## Technology Stack

- **React 18.3** - UI library
- **Quill.js** - Rich text editor
- **React Router** - Client-side routing
- **WebSocket API** - Real-time communication
- **Axios** - HTTP client

## Features

- Real-time collaborative document editing
- Rich text formatting (bold, italic, headers, lists, etc.)
- Auto-save functionality
- WebSocket-based synchronization
- Responsive user interface

## Development

### Prerequisites

- Node.js 18+ and npm

### Installation

```bash
npm install
```

### Running Locally

```bash
npm start
```

The application will start on http://localhost:3000

### Building for Production

```bash
npm run build
```

This creates an optimized production build in the `build` folder.

## Project Structure

```
src/
├── App.js              # Main app component with routing
├── Home.js             # Landing page component
├── TextEditor.js       # Main editor component with WebSocket
├── App.css             # App styles
├── Home.css            # Home page styles
├── TextEditor.css      # Editor styles
└── index.js            # Application entry point
```

## Key Components

### TextEditor.js

Main component that handles:
- WebSocket connection management
- Quill editor initialization
- Real-time change synchronization
- Document loading and saving
- Auto-save functionality

### App.js

Router configuration:
- `/` - Home page
- `/new` - Create new document (redirects to random ID)
- `/editor/:docId` - Document editor

## WebSocket Communication

The frontend communicates with the backend via WebSocket:

- **get-document**: Request document from database
- **changes-received**: Send changes to other users
- **save-changes**: Persist document to database
- **update-document**: Receive updates from other users

## Environment Variables

For local development, ensure the backend is running on:
- API: http://localhost:8000
- WebSocket: ws://localhost:8000

For production, these are configured via Nginx reverse proxy.

## Testing

```bash
npm test
```

## Learn More

- [React Documentation](https://reactjs.org/)
- [Quill.js Documentation](https://quilljs.com/)
- [WebSocket API](https://developer.mozilla.org/en-US/docs/Web/API/WebSocket)
