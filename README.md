# smartfix-school-maintenance-system
import "./App.css";


function App() {
  return (
    <div className="app-container">
      <header className="app-header">
        <h1>🏫 SmartFix</h1>
        <p className="subtitle">School Maintenance Reporting System</p>
      </header>


      <main>
        <form className="report-form">
          {/* Damage Photo */}
          <div className="form-group">
            <label htmlFor="damagePhoto">📷 Damage Photo</label>
            <input
              id="damagePhoto"
              type="file"
              accept="image/*"
              capture="environment"
            />
          </div>


          {/* Building */}
          <div className="form-group">
            <label htmlFor="building">🏢 Building</label>
            <select id="building" defaultValue="">
              <option value="" disabled>
                Select Building
              </option>
              <option>Main Building</option>
              <option>Admin Building</option>
              <option>Classroom Building</option>
              <option>Dormitory</option>
              <option>Others</option>
            </select>
          </div>


          {/* Floor */}
          <div className="form-group">
            <label htmlFor="floor">🏢 Floor</label>
            <select id="floor" defaultValue="">
              <option value="" disabled>
                Select Floor
              </option>
              <option>Ground Floor</option>
              <option>2nd Floor</option>
              <option>3rd Floor</option>
              <option>4th Floor</option>
            </select>
          </div>


          {/* Room Number */}
          <div className="form-group">
            <label htmlFor="roomNumber">🚪 Room Number</label>
            <input
              id="roomNumber"
              type="text"
              placeholder="Example: Room 205"
            />
          </div>


          {/* Repair Description */}
          <div className="form-group">
            <label htmlFor="repairDesc">🔧 What needs repair?</label>
            <textarea
              id="repairDesc"
              rows="4"
              placeholder="Describe the damaged item..."
            ></textarea>
          </div>


          {/* Urgency */}
          <div className="form-group">
            <label htmlFor="urgency">⚠️ Urgency</label>
            <select id="urgency" defaultValue="Medium">
              <option>Low</option>
              <option>Medium</option>
              <option>High</option>
              <option>Emergency</option>
              <option>Others</option>
            </select>
          </div>


          {/* Submit */}
          <button type="submit" className="submit-btn">
            🚀 Submit Report
          </button>
        </form>
      </main>
    </div>
  );
}


export default App;







/* 🌐 Global reset */
body {
  font-family: "Segoe UI", Roboto, sans-serif;
  background: url("images/images/som.png") no-repeat center center fixed;
  background-size: cover;
  margin: 0;
  padding: 0;
  color: #333;
}


/* ✨ Overlay for readability */
body::before {
  content: "";
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(255, 255, 255, 0.25);
  backdrop-filter: blur(3px);
  z-index: -1;
}


/* 🧊 Container (Glass effect) */
.app-container {
  max-width: 700px;
  margin: 80px auto;
  padding: 30px;
  background: rgba(255, 255, 255, 0.6);
  border-radius: 20px;
  border: 2px solid rgba(255, 255, 255, 0.7);
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.25);
  backdrop-filter: blur(10px) saturate(150%);
  -webkit-backdrop-filter: blur(10px) saturate(150%);
}


/* 🏫 Header */
.app-header {
  text-align: center;
  margin-bottom: 30px;
}


.app-header h1 {
  font-size: 2.5rem;
  color: #0e4d92;
  text-shadow: 1px 1px 3px rgba(0, 0, 0, 0.25);
}


.subtitle {
  font-size: 1rem;
  color: #34495e;
}


/* 🧾 Form layout */
.report-form {
  display: flex;
  flex-direction: column;
  gap: 20px;
}


.form-group {
  display: flex;
  flex-direction: column;
}


.form-group label {
  font-weight: 600;
  margin-bottom: 8px;
  color: #2c3e50;
}


/* 🖊️ Inputs */
input[type="text"],
input[type="file"],
select,
textarea {
  padding: 12px;
  border: 1px solid rgba(0, 0, 0, 0.2);
  border-radius: 10px;
  font-size: 1rem;
  background: rgba(255, 255, 255, 0.85);
  color: #2c3e50;
  transition: all 0.3s ease;
}


input:focus,
select:focus,
textarea:focus {
  border-color: #3498db;
  background: rgba(255, 255, 255, 0.95);
  outline: none;
}


/* 🚀 Button */
.submit-btn {
  width: 100%;
  padding: 12px;
  background: linear-gradient(135deg, #3498db, #1a5276);
  color: #fff;
  font-size: 1rem;
  font-weight: bold;
  border: none;
  border-radius: 10px;
  cursor: pointer;
  transition: background 0.3s ease, transform 0.2s ease;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.25);
}


.submit-btn:hover {
  background: linear-gradient(135deg, #2980b9, #154360);
  transform: scale(1.03);
}


/* 📱 Responsive design */
@media (max-width: 768px) {
  .app-container {
    width: 90%;
    margin: 40px auto;
    padding: 20px;
  }


  .app-header h1 {
    font-size: 1.8rem;
  }
}





