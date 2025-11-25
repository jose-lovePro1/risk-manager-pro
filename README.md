// App.jsx
import React, { useState } from "react";

function App() {
  const [inputValue, setInputValue] = useState("");
  const [messages, setMessages] = useState([]);

  // Fonksyon pou ajoute mesaj nan lis la
  const handleSend = () => {
    if (inputValue.trim() === "") return;
    setMessages([...messages, inputValue]);
    setInputValue("");
  };

  return (
    <div className="app-container" style={styles.container}>
      <h1 style={styles.title}>Aplikasyon Ou</h1>
      
      <div style={styles.chatBox}>
        {messages.length === 0 && <p>Aucun mesaj ankò...</p>}
        {messages.map((msg, index) => (
          <div key={index} style={styles.message}>{msg}</div>
        ))}
      </div>
      
      <div style={styles.inputContainer}>
        <input
          type="text"
          placeholder="Ekri yon bagay..."
          value={inputValue}
          onChange={(e) => setInputValue(e.target.value)}
          style={styles.input}
        />
        <button onClick={handleSend} style={styles.button}>Voye</button>
      </div>
    </div>
  );
}

// Style inline pou senplisite
const styles = {
  container: { maxWidth: 500, margin: "50px auto", fontFamily: "Arial, sans-serif" },
  title: { textAlign: "center", marginBottom: 20 },
  chatBox: { minHeight: 200, border: "1px solid #ccc", padding: 10, marginBottom: 10 },
  message: { padding: 5, borderBottom: "1px solid #eee" },
  inputContainer: { display: "flex", gap: 10 },
  input: { flex: 1, padding: 10, fontSize: 16 },
  button: { padding: "10px 20px", fontSize: 16, cursor: "pointer" }
};

export default App;# risk-manager-pro
