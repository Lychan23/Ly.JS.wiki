# Ly.JS: A Comprehensive Template for Discord with Next.js and Discord.js Integration

## Overview

Ly.JS is a powerful template designed to facilitate the creation of Discord bots and applications using the Next.js framework in combination with Discord.js. This template provides a structured and efficient starting point for developers looking to integrate web functionalities with Discord bot capabilities.

## Features

- **Next.js Integration**: Utilize the robust features of Next.js, including server-side rendering, static site generation, and API routes.
- **Discord.js Integration**: Seamlessly create and manage Discord bots with the extensive Discord.js library.
- **Template Structure**: Organized and modular codebase to ensure scalability and maintainability.
- **TypeScript Support**: Leverage TypeScript for type safety and enhanced development experience.
- **Environment Configuration**: Simplified configuration management for different environments (development, production).
- **Ready-to-Deploy**: Out-of-the-box support for deployment on popular platforms like Vercel and Heroku.

## Getting Started

### Prerequisites

Before you begin, ensure you have met the following requirements:

- Node.js and npm installed
- A Discord account and a server where you have permission to add a bot
- A GitHub account for version control

### Installation

1. **Clone the Repository**:
    ```bash
    git clone https://github.com/Lychan23/Ly.JS.git
    cd Ly.JS
    ```

2. **Install Dependencies**:
    ```bash
    npm install
    ```

3. **Environment Variables**:
    Create a `.env` file in the root directory and add the following variables:
    ```plaintext
    DISCORD_TOKEN=your_discord_bot_token
    NEXT_PUBLIC_DISCORD_CLIENT_ID=your_discord_client_id
    NEXT_PUBLIC_DISCORD_CHANNEL_ID=your_discord_channel_id
    ```

### Running the Application

To start the development server, run:
```bash
npm run start
```
Navigate to `http://localhost:3000` to see your Next.js application in action.

To start the Discord bot, run:
```bash
npm run svr
```
Ensure your bot is added to your Discord server and has the appropriate permissions.

## Project Structure

Here's an overview of the project's structure:

```
Ly.JS/
├── src/
│   ├── commands/
│   │   └── ping.js
│   ├── events/
│   │   └── ready.js
│   └── index.js
├── app/
│   ├── globals.css
│   ├── page.tsx
│   └── layout.tsx
├── public/
├── .env
├── package.json
├── next.config.js
└── README.md
```

### Key Directories and Files

- **src/**: Contains the bot-related code, including commands and events.
- **app/**: Contains the Next.js pages and API routes.
- **.env.**: Environment variables for configuration.
- **next.config.js**: Configuration file for Next.js.

## Customization

### Adding a New Command

1. Create a new file in the `src/commands` directory, e.g., `hello.js`:
    ```javascript
    module.exports = {
        name: 'hello',
        description: 'Replies with a greeting message',
        execute(message, args) {
            message.channel.send('Hello, world!');
        },
    };
    ```

2. Update the `index.js` to include the new command:
    ```javascript
    const hello = require('./commands/hello');
    client.commands.set(hello.name, hello);
    ```

### Creating a New Page

1. Create a new file in the `pages` directory, e.g., `page.tsx`:
    ```javascript
    const About = () => {
        return (
            <div>
                <h1>About Us</h1>
                <p>Welcome to Ly.JS, your template for integrating Discord.js with Next.js.</p>
            </div>
        );
    };

    export default About;
    ```

2. Navigate to `http://localhost:3000/about` to see the new page.

## Deployment

### Deploying to Vercel

1. **Login to Vercel** and import your repository.
2. **Set Environment Variables** in the Vercel dashboard.
3. **Deploy** the application.

### Deploying the Bot to Heroku

1. **Login to Heroku** and create a new application.
2. **Connect the GitHub Repository**.
3. **Set Environment Variables** in the Heroku dashboard.
4. **Deploy** the bot.

## Contributing

We welcome contributions! Please follow these steps to contribute:

1. Fork the repository.
2. Create a new branch.
3. Make your changes and commit them.
4. Push to your branch.
5. Create a pull request.

## License

This project is licensed under the MIT License.

---

For any issues or feature requests, please open an issue on the [GitHub repository](https://github.com/yourusername/Ly.JS/issues).

---

Happy coding! 🎉

---

