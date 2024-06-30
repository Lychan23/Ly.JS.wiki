# Configuration Guide for Ly.JS

This guide provides the necessary steps to configure Ly.JS for seamless integration with Discord.js and Next.js without focusing on folder structuring.

## Prerequisites

Ensure you have the following installed and set up:

- Node.js and npm
- Discord Developer Account to create and manage your bot
- GitHub Account for version control and repository management

## Step-by-Step Configuration

### 1. Clone the Repository

First, clone the Ly.JS repository to your local machine:

```
git clone https://github.com/yourusername/Ly.JS.git
cd Ly.JS
```

### 2. Install Dependencies

Install the required npm packages:

```
npm install
```

### 3. Set Up Environment Variables

Create a `.env.local` file in the root directory of your project and add the necessary environment variables:

```
DISCORD_TOKEN=your_discord_bot_token
NEXT_PUBLIC_DISCORD_CLIENT_ID=your_discord_client_id
NEXT_PUBLIC_DISCORD_CHANNEL_ID=your_discord_channel_id
```

Explanation of Environment Variables:

- DISCORD_TOKEN: Your Discord bot token, which you can obtain from the Discord Developer Portal.
- NEXT_PUBLIC_DISCORD_CLIENT_ID: Your Discord application's client ID.
- NEXT_PUBLIC_DISCORD_CHANNEL_ID: Your Discord application's channel ID.

### 4. Running the Next.js Application

To start the Next.js development server, use the following command:

```
npm run start
```

This will start the server, and you can view the application in your browser at `http://localhost:3000`.

### 5. Running the Discord Bot

To start the Discord bot, use the following command:

```
npm run vstart || npm run svr
```

Ensure your bot is added to your Discord server and has the necessary permissions to operate.

