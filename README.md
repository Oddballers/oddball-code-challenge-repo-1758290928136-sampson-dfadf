# oddball-code-challenge-repo-1758290928136-sampson-dfadf

# Coding Challenge

## Problem Description
Hello Bryce! This coding challenge is designed for the dfadf position and is appropriate for a junior level developer. In this challenge, you'll work with Firebase and React to create a simple application that manages a list of tasks. You'll need to implement features to add, remove, and display tasks.

## Requirements
- Create a React application that connects to Firebase.
- Users should be able to add new tasks to the list.
- Users should be able to delete tasks from the list.
- All tasks should be displayed on the main page.
- The application should handle loading states and errors gracefully.

## Technical Specifications  
- Use React (create-react-app is acceptable).
- Use Firebase Firestore for database storage.
- Ensure the application is responsive and user-friendly.
- The application should be completed within 90 minutes.

## Starter Files

### File 1: App.js
```javascript
import React, { useEffect, useState } from 'react';
import firebase from 'firebase/app';
import 'firebase/firestore';

// Firebase configuration
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_AUTH_DOMAIN",
  projectId: "YOUR_PROJECT_ID",
};

// Initialize Firebase
if (!firebase.apps.length) {
  firebase.initializeApp(firebaseConfig);
}

const db = firebase.firestore();

function App() {
  const [tasks, setTasks] = useState([]);
  const [task, setTask] = useState('');

  useEffect(() => {
    const unsubscribe = db.collection('tasks').onSnapshot(snapshot => {
      const tasksData = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
      setTasks(tasksData);
    });
    return () => unsubscribe();
  }, []);

  const addTask = async () => {
    if (task) {
      await db.collection('tasks').add({ name: task });
      setTask('');
    }
  };

  const deleteTask = async (id) => {
    await db.collection('tasks').doc(id).delete();
  };

  return (
    <div>
      <h1>Task Manager</h1>
      <input 
        type="text" 
        value={task} 
        onChange={(e) => setTask(e.target.value)} 
        placeholder="Add a new task" 
      />
      <button onClick={addTask}>Add Task</button>
      <ul>
        {tasks.map(task => (
          <li key={task.id}>
            {task.name} 
            <button onClick={() => deleteTask(task.id)}>Delete</button>
          </li>
        ))}
      </ul>
    </div>
  );
}

export default App;
```

### File 2: index.js  
```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import App from './App';
import './index.css';

ReactDOM.render(
  <React.StrictMode>
    <App />
  </React.StrictMode>,
  document.getElementById('root')
);
```

### File 3: index.css  
```css
body {
  font-family: Arial, sans-serif;
  margin: 0;
  padding: 20px;
}

h1 {
  color: #333;
}

input {
  margin-right: 10px;
}

button {
  cursor: pointer;
}
```

## Sample Data (if applicable)
The Firestore database should contain a collection named "tasks" with documents that have a "name" field. Example data could look like:
- Document ID: "1", name: "Task 1"
- Document ID: "2", name: "Task 2"

## Evaluation Criteria
- Correctness: Does the application function as intended?
- Code Quality: Is the code clean, organized, and easy to read?
- Use of Firebase: Is Firebase implemented correctly?
- User Experience: Is the application responsive and user-friendly?

## Submission Instructions
Please submit your completed application as a ZIP file containing all the source code and any necessary documentation. Ensure that it is runnable with `npm start`. Include your Firebase configuration details in a safe manner (do not expose sensitive keys).