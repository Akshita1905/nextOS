# Arch ISO Studio

A desktop application for creating custom Arch Linux ISOs with pre-configured settings.

## Features

- Base system selection with essential components
- Pre-configured driver selection (NVIDIA, AMD, Intel)
- Desktop environment and window manager selection
- Software package selection
- System tweaks and preferences
- ISO generation with save functionality

## Prerequisites

- Node.js (v14 or later)
- npm (v6 or later)
- Arch Linux system with the following packages installed:
  - archiso
  - pacstrap
  - mkarchiso

## Installation

1. Install dependencies:
```bash
npm install
```

2. Build the application:
```bash
npm run build
```

3. Start the application:
```bash
npm start
```

## Development

To run the application in development mode:

```bash
npm run watch
```

## Building the Application

To create a distributable package:

```bash
npm run package
```

The packaged application will be available in the `dist` directory.

## Project Structure

```
nextos/
├── src/
│   ├── components/         # React components
│   ├── context/           # React context for state management
│   ├── services/          # Backend services
│   └── App.js             # Main application component
├── main.js                # Electron main process
├── package.json           # Project configuration
└── webpack.config.js      # Webpack configuration
```

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Acknowledgments

- Inspired by ChrisTitusTech's MicroWin
- Built with Electron and React
- Uses Material-UI for the interface 