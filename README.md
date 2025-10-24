# SmartSplit

A modern expense splitting application built with React and Next.js, designed to help groups manage shared expenses efficiently.

## Features

- **Group Management**: Create and manage multiple expense groups
- **Expense Tracking**: Track shared expenses in real-time
- **Smart Reminders**: Automated payment reminders
- **Payment Processing**: Integrated payment system
- **Analytics**: Detailed expense summaries and insights
- **Responsive Design**: Works seamlessly on all devices

## Tech Stack

- **Frontend**: React 18, Next.js 14
- **Styling**: Tailwind CSS
- **State Management**: React Context API
- **Routing**: React Router
- **Build Tool**: Vite

## Getting Started

### Prerequisites

- Node.js (version 16 or higher)
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd smartsplit
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open your browser and navigate to `http://localhost:3000`

## Project Structure

```
smartsplit/
├── public/
│   ├── vite.svg
│   └── logo.png
├── src/
│   ├── assets/
│   ├── components/
│   │   ├── Navbar.jsx
│   │   ├── Footer.jsx
│   │   └── ...
│   ├── pages/
│   │   ├── Home.jsx
│   │   ├── Dashboard.jsx
│   │   ├── Summary.jsx
│   │   ├── Group.jsx
│   │   ├── Reminders.jsx
│   │   └── PayNow.jsx
│   ├── App.jsx
│   ├── main.jsx
│   ├── index.css
│   └── context/
│       └── AuthContext.jsx
├── tailwind.config.js
├── package.json
├── package-lock.json
├── vite.config.js
├── postcss.config.js
├── eslint.config.js
├── index.html
├── .gitignore
├── FEATURES.md
├── TODO.md
└── README.md
```

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run lint` - Run ESLint

## Features Overview

### Dashboard
- Overview of all expenses and balances
- Quick actions for common tasks
- Recent activity feed

### Groups
- Create and manage expense groups
- Add/remove members
- Set group preferences

### Expenses
- Add new expenses
- Categorize expenses
- Split expenses among members

### Reminders
- Send payment reminders
- Track reminder status
- Automated follow-ups

### Payments
- Process payments
- View payment history
- Multiple payment methods

### Analytics
- Expense summaries
- Category breakdowns
- Spending insights

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## License

This project is licensed under the MIT License.

## Support

For support, email support@smartsplit.com or create an issue in the repository.

