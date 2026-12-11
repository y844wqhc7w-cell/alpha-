import React, { useState, useEffect } from "react";
import "./App.css";

export default function App() {
  const [active, setActive] = useState("Home");
  const [dark, setDark] = useState(true);
  const [notes, setNotes] = useState(
    localStorage.getItem("alpha-notes") || ""
  );
  const [url, setUrl] = useState("https://www.google.com");

  const apps = [
    ["🌐", "Browser"],
    ["🤖", "Alpha AI"],
    ["⚙️", "Settings"],
    ["🖼️", "Gallery"],
    ["🎵", "Music"],
    ["🧮", "Calculator"],
    ["🏬", "Alpha Store"],
    ["📝", "Notes"]
  ];

  useEffect(() => {
    localStorage.setItem("alpha-notes", notes);
  }, [notes]);

  const openApp = (name) => setActive(name);

  return (
    <div className={`phone ${dark ? "dark" : "light"}`}>
      <div className="status">
        <span>9:41</span>
        <span>●●●  Wi-Fi  🔋</span>
      </div>

      <header>
        <h2>ALPHA<span>®</span></h2>
        <small>TECHNOLOGIES</small>
      </header>

      {active === "Home" ? (
        <>
          <section className="welcome">
            <p>WELCOME BACK</p>
            <h1>Discover<br />your world.</h1>
            <p>ALPHA OS 1.0</p>
          </section>

          <div className="app-grid">
            {apps.map(([icon, name]) => (
              <button
                className="app"
                key={name}
                onClick={() => openApp(name)}
              >
                <span>{icon}</span>
                {name}
              </button>
            ))}
          </div>
        </>
      ) : (
        <main>
          <button className="back" onClick={() => setActive("Home")}>
            ← Home
          </button>

          <h1>{active}</h1>

          {active === "Browser" && (
            <>
              <input
                value={url}
                onChange={e => setUrl(e.target.value)}
                placeholder="Enter website address"
              />
              <button onClick={() => {
                let address = url.startsWith("http")
                  ? url
                  : "https://" + url;
                window.open(address, "_blank");
              }}>
                Open Website
              </button>
            </>
          )}

          {active === "Alpha AI" && (
            <div className="card">
              <h2>ALPHA INTELLIGENCE</h2>
              <p>Your intelligent assistant.</p>
              <a href="https://chatgpt.com" target="_blank">
                Open AI Assistant ↗
              </a>
            </div>
          )}

          {active === "Settings" && (
            <div className="card">
              <h3>Appearance</h3>
              <button onClick={() => setDark(!dark)}>
                Switch to {dark ? "Light" : "Dark"} Mode
              </button>
              <p>System: ALPHA OS 1.0</p>
              <p>Brand: ALPHA TECHNOLOGIES</p>
            </div>
          )}

          {active === "Notes" && (
            <textarea
              value={notes}
              onChange={e => setNotes(e.target.value)}
              placeholder="Write your notes..."
            />
          )}

          {active === "Calculator" && (
            <div className="card">
              <Calculator />
            </div>
          )}

          {active === "Gallery" && (
            <div className="card">
              <h2>Your Gallery</h2>
              <p>Your photos will appear here.</p>
            </div>
          )}

          {active === "Music" && (
            <div className="card">
              <h2>ALPHA MUSIC</h2>
              <p>Your music player</p>
              <p>Music player interface coming soon.</p>
            </div>
          )}

          {active === "Alpha Store" && (
            <div className="card">
              <h2>ALPHA STORE</h2>
              <p>Your application marketplace.</p>
              <p>More applications coming soon.</p>
            </div>
          )}
        </main>
      )}

      <nav>
       