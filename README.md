![](https://heatbadger.vercel.app/github/readme/contributte/digitalpaint/?deprecated=1)

<p align=center>
    <a href="https://bit.ly/ctteg"><img src="https://badgen.net/badge/support/gitter/cyan"></a>
    <a href="https://bit.ly/cttfo"><img src="https://badgen.net/badge/support/forum/yellow"></a>
    <a href="https://contributte.org/partners.html"><img src="https://badgen.net/badge/sponsor/donations/F96854"></a>
</p>

<p align=center>
    Website 🚀 <a href="https://contributte.org">contributte.org</a> | Contact 👨🏻‍💻 <a href="https://f3l1x.io">f3l1x.io</a> | Twitter 🐦 <a href="https://twitter.com/contributte">@contributte</a>
</p>

## Disclaimer

| :warning: | This project is no longer being maintained. |
|---|---|

## About

This repository contains PHP tools for interacting with Digital Paint: Paintball 2.0 game servers. It was originally designed to query server status, player information, and provide administrative capabilities through RCON (Remote Console) commands.

## Features

- **libdpserver v3.0** - PHP library for Digital Paint server communication
- **Server Status Queries** - Check server online status, map, players, scores
- **Player Information** - Get detailed player stats including ping, team, scores
- **Team & Score Tracking** - Monitor team colors (red, blue, yellow, purple) and points
- **RCON Support** - Administrative commands for server management
- **Server List Integration** - Query Digital Paint server list at dplogin.com

## Components

### dp2lib/dp2lib.php
Core library (`DigitalPaintServer` class) for communicating with Digital Paint servers via UDP protocol:
- Server status and player queries
- RCON commands (kick, ban, map change, variable management)
- Funname (colored text) parsing and HTML conversion
- Map rotation and bot management

### models/DPTool.php
Model class for organizing server information into structured arrays:
- Server information (name, IP, map, players, scores)
- Technical information (build version, game settings, admin info)

### models/ServerList.php
(If exists) Helper for managing server lists

## Usage Example

```php
<?php
require_once 'dptools/dp2lib/dp2lib.php';

// Connect to a Digital Paint server
$dps = new DigitalPaintServer('127.0.0.1', 27910);

// Check if server is online
if ($dps->is_online()) {
    echo "Server: " . $dps->get_server_name() . "\n";
    echo "Map: " . $dps->get_map() . "\n";

    // Get players
    $players = $dps->get_players();
    foreach ($players as $player) {
        echo $player['name'] . " - Team: " . $player['team'] . " - Score: " . $player['score'] . "\n";
    }

    // Get scores
    $scores = $dps->get_scores();
    print_r($scores);
}
```

## Requirements

- PHP 4+ (legacy codebase)
- UDP socket support (`fsockopen`)
- Access to Digital Paint: Paintball 2.0 game servers

## Credits

The libdpserver library was originally written by sk89q (Copyright 2006-2008) and released under GPL v2 license.

## Development

This package was maintained by these authors.

<a href="https://github.com/f3l1x">
  <img width="80" height="80" src="https://avatars2.githubusercontent.com/u/538058?v=3&s=80">
</a>

-----

Consider to [support](https://contributte.org/partners.html) **contributte** development team.
Also thank you for using this package.
