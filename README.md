# ReactHooks


Certainly! Here’s an example of a React application with two components: one that does not use useCallback and simply passes a function as a prop to a child component. This can lead to unnecessary re-renders of the child component whenever the parent component re-renders.

Example Without useCallback

import React, { useState } from 'react';

const ChildComponent = React.memo(({ handleClick }) => {
    console.log('Child component rendered');
    return <button onClick={handleClick}>Click Me</button>;
});

const ParentComponent = () => {
    const [count, setCount] = useState(0);

    // Function defined directly in the component
    const handleClick = () => {
        console.log('Button clicked');
    };

    return (
        <div>
            <h1>Count: {count}</h1>
            <button onClick={() => setCount(count + 1)}>Increment</button>
            <ChildComponent handleClick={handleClick} />
        </div>
    );
};

export default ParentComponent;


Explanation

Child Component: The ChildComponent uses React.memo to prevent unnecessary re-renders. However, since the handleClick function is defined directly in the ParentComponent, it will be recreated every time the ParentComponent renders.

Parent Component: The ParentComponent maintains a state variable count. When the "Increment" button is clicked, it updates the count, causing the ParentComponent to re-render. This also causes the handleClick function to be redefined, which in turn causes the ChildComponent to re-render even though the function's logic hasn't changed.

Key Points

Re-renders: The ChildComponent will log "Child component rendered" every time the parent re-renders, which can be inefficient in larger applications.
Performance: Not using useCallback can lead to performance issues, especially when passing functions to deeply nested components or when the child components are complex.

This example illustrates how omitting useCallback can lead to unnecessary re-renders and potential performance drawbacks in your React application.
