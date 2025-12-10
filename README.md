<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Shift Rota Lite</title>

  <style>
    body {
      font-family: Arial, sans-serif;
      max-width: 600px;
      margin: auto;
      padding: 20px;
    }
    .shift {
      border: 1px solid #ccc;
      padding: 12px;
      margin-bottom: 10px;
      border-radius: 8px;
    }
    .claimed {
      background-color: #e8ffe8;
    }
    button {
      margin-top: 8px;
    }
  </style>
</head>

<body>
  <h1>Shift Rota Lite</h1>

  <!-- Manager creates shifts -->
  <h2>Create a Shift (Manager)</h2>
  <input id="shiftDate" type="date" />
  <input id="shiftTime" type="time" />
  <button id="createShiftBtn">Create Shift</button>

  <hr>

  <!-- Team members claim/unclaim -->
  <h2>Available Shifts</h2>
  <div id="shiftList"></div>

  <!-- Firebase SDK (v11 modular CDN) -->
  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/11.0.0/firebase-app.js";
    import {
      getFirestore,
      collection,
      addDoc,
      onSnapshot,
      updateDoc,
      doc,
    } from "https://www.gstatic.com/firebasejs/11.0.0/firebase-firestore.js";

    // 🔴🔴 IMPORTANT: Replace these with YOUR Firebase config values 🔴🔴
    const firebaseConfig = {
      apiKey: "AIzaSyBBkc8w02yjS3AWyO1KuUNgvNwnjqOskPs",
      authDomain: "shift-rota-lite.firebaseapp.com",
      projectId: "shift-rota-lite",
      storageBucket: "shift-rota-lite.firebasestorage.app",
      messagingSenderId: "322662554924",
      appId: "1:322662554924:web:dbd94aa1656b3dccc76089",
    };

    // Initialize Firebase
    const app = initializeApp(firebaseConfig);
    const db = getFirestore(app);

    const shiftList = document.getElementById("shiftList");
    const createShiftBtn = document.getElementById("createShiftBtn");

    // -------------------------------
    // 1️⃣ MANAGER CREATES SHIFTS
    // -------------------------------
    createShiftBtn.addEventListener("click", async () => {
      const date = document.getElementById("shiftDate").value;
      const time = document.getElementById("shiftTime").value;

      if (!date || !time) {
        alert("Please select both date and time.");
        return;
      }

      await addDoc(collection(db, "shifts"), {
        date,
        time,
        claimedBy: null, // nobody has claimed yet
      });
    });

    // -------------------------------
    // 2️⃣ REAL-TIME LISTENER
    // -------------------------------
    onSnapshot(collection(db, "shifts"), (snapshot) => {
      shiftList.innerHTML = ""; // clear list

      snapshot.forEach((docSnap) => {
        const shift = docSnap.data();
        const id = docSnap.id;

        const div = document.createElement("div");
        div.className = "shift";

        if (shift.claimedBy) div.classList.add("claimed");

        div.innerHTML = `
          <strong>${shift.date}</strong> at <strong>${shift.time}</strong><br>
          ${shift.claimedBy ? `Claimed by: ${shift.claimedBy}` : "Not claimed"}
          <br>
        `;

        // Claim button
        const claimBtn = document.createElement("button");
        claimBtn.textContent = shift.claimedBy ? "Unclaim" : "Claim";

        claimBtn.onclick = async () => {
          const shiftRef = doc(db, "shifts", id);

          await updateDoc(shiftRef, {
            claimedBy: shift.claimedBy ? null : "Team Member",
            // Later we will replace "Team Member" with actual user name or ID
          });
        };

        div.appendChild(claimBtn);
        shiftList.appendChild(div);
      });
    });
  </script>
</body>
</html>
