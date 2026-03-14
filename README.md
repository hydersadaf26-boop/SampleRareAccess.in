import React from 'react';
import { Navbar } from './components/Navbar';
import { Hero } from './components/Hero';
import { TechnicalRegistry } from './components/TechnicalRegistry';

export default function App() {
  return (
    <div className="min-h-screen bg-brand-dark">
      <Navbar />
      <main>
        <Hero />
        <TechnicalRegistry />
      </main>
    </div>
  );
}
