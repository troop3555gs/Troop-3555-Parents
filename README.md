<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Troop 3555 Brownie Bulletin</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #fff7e6;
      color: #3b2414;
    }

    header {
      background: #5b3518;
      color: white;
      text-align: center;
      padding: 30px 15px;
      border-bottom: 8px solid #f4c542;
    }

    header h1 {
      margin: 0;
      font-size: 2.4rem;
    }

    header p {
      font-size: 1.1rem;
      color: #ffeaa7;
    }

    .month-box {
      background: white;
      color: #0b7a35;
      display: inline-block;
      margin-top: 15px;
      padding: 10px 25px;
      border-radius: 20px;
      font-weight: bold;
    }

    .dashboard {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 18px;
      padding: 25px;
      max-width: 1300px;
      margin: auto;
    }

    .card {
      background: white;
      border-radius: 18px;
      padding: 18px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.12);
      border-top: 8px solid #0b7a35;
    }

    .card h2 {
      margin-top: 0;
      color: #5b3518;
      font-size: 1.3rem;
    }

    textarea, input {
      width: 100%;
      box-sizing: border-box;
      border: 1px solid #d8c7a5;
      border-radius: 10px;
      padding: 10px;
      font-size: 1rem;
      margin-top: 8px;
      min-height: 90px;
      background: #fffdf8;
    }

    input {
      min-height: auto;
    }

    .checklist label {
      display: block;
      margin: 8px 0;
    }

    footer {
      max-width: 1100px;
      margin: 20px auto;
      background: white;
      border-radius: 18px;
      padding: 25px;
      text-align: center;
      box-shadow: 0 4px 10px rgba(0,0,0,0.12);
    }

    .promise {
      background: #fff3c4;
      padding: 15px;
      border-radius: 15px;
      margin-bottom: 20px;
    }

    button {
      background: #0b7a35;
      color: white;
      border: none;
      padding: 12px 22px;
      border-radius: 25px;
      font-size: 1rem;
      cursor: pointer;
      margin: 5px;
    }

    button:hover {
      background: #075925;
    }

    @media print {
      button {
        display: none;
      }
    }
  </style>
</head>

<body>

<header>
  <h1>🍪 Troop 3555 Brownie Bulletin</h1>
  <p>Monthly Newsletter • Growing in friendship, confidence, and courage!</p>
  <div class="month-box" contenteditable="true">Month / Year</div>
</header>

<main class="dashboard">

  <section class="card">
    <h2>🗓 Upcoming Meetings</h2>
    <textarea placeholder="Add meeting dates, times, location, and what to bring..."></textarea>
  </section>

  <section class="card">
    <h2>🎖 Badge Work</h2>
    <textarea placeholder="Add badge name, skills, and at-home activities..."></textarea>
  </section>

  <section class="card">
    <h2>🎉 Upcoming Events</h2>
    <textarea placeholder="Add event names, dates, times, and locations..."></textarea>
  </section>

  <section class="card">
    <h2>💚 Service Projects</h2>
    <textarea placeholder="Add service project details and donation needs..."></textarea>
  </section>

  <section class="card">
    <h2>📌 Reminders</h2>
    <textarea placeholder="Add reminders, permission slips, uniform notes, etc..."></textarea>
  </section>

  <section class="card">
    <h2>🙋 Volunteer Needs</h2>
    <div class="checklist">
      <label><input type="checkbox"> Snack helper</label>
      <label><input type="checkbox"> Driver</label>
      <label><input type="checkbox"> Meeting helper</label>
      <label><input type="checkbox"> Event chaperone</label>
      <label><input type="checkbox"> Supplies</label>
    </div>
    <input placeholder="Sign-up link or notes..." />
  </section>

  <section class="card">
    <h2>🎂 Birthdays</h2>
    <textarea placeholder="Add Brownie birthdays for the month..."></textarea>
  </section>

  <section class="card">
    <h2>🌟 Troop Highlights</h2>
    <textarea placeholder="Add what the troop did last month and favorite memories..."></textarea>
  </section>

  <section class="card">
    <h2>👨‍👩‍👧 Parent Corner</h2>
    <textarea placeholder="Add notes for parents and families..."></textarea>
  </section>

  <section class="card">
    <h2>📅 Important Dates</h2>
    <textarea placeholder="Add deadlines, meetings, ceremonies, and events..."></textarea>
  </section>

</main>

<footer>
  <div class="promise">
    <h2>Girl Scout Promise</h2>
    <p>
      On my honor, I will try:<br>
      To serve God and my country,<br>
      To help people at all times,<br>
      And to live by the Girl Scout Law.
    </p>
  </div>

  <h3>Troop Contact</h3>
  <input placeholder="Leader Name" />
  <input placeholder="Email" />
  <input placeholder="Phone" />

  <p>💛 Thank you for supporting Troop 3555!</p>

  <button onclick="window.print()">Print Newsletter</button>
</footer>

</body>
</html>
