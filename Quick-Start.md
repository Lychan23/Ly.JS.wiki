# Quick Start Guide

## Introduction

Welcome to the **Quick Start Guide** for the Ly.JS library. This guide will help you quickly integrate Ly.JS into your project.

---

## Step 1: Add Ly.JS Script

Include the Ly.JS script in your `app/layout.tsx` file. This script initializes Ly.JS when the component mounts.

```tsx
// app/layout.tsx
import React, { useEffect } from 'react';
import './globals.css';

const RootLayout = ({ children }) => {
    useEffect(() => {
        const script = document.createElement('script');
        script.src = "https://cdn.jsdelivr.net/gh/Lychan23/Ly.JS/main.js";
        script.onload = () => {
            if (window.LyJS) {
                window.LyJS.init({
                    option1: 'value1',
                    option2: 'value2'
                });
            }
        };
        document.body.appendChild(script);
    }, []);

    return (
        <div>
            {children}
        </div>
    );
};

export default RootLayout;
