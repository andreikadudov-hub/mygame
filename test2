const express = require("express");
const { createServer } = require("http");
const path = require("path");
const { Server: ColyseusServer, Room } = require("colyseus");
const { WebSocketTransport } = require("@colyseus/ws-transport");
const { Schema, MapSchema, defineTypes } = require("@colyseus/schema");

// --- Константы мира ---
const MAP_W = 2000;
const MAP_H = 2000;
const PELLET_COUNT = 150;
const START_MASS = 10;

const radiusOf = (mass) => Math.sqrt(mass) * 4;

// --- Синхронизируемое состояние ---
class Player extends Schema {
  constructor() {
    super();
    this.x = 0;
    this.y = 0;
    this.mass = START_MASS;
    this.name = "";
    this.hue = 0;
    this.avatar = ""; // ссылка на картинку кружка
  }
}
defineTypes(Player, {
  x: "number", y: "number", mass: "number",
  name: "string", hue: "number", avatar: "string"
});

class Pellet extends Schema {
  constructor() {
    super();
    this.x = 0;
    this.y = 0;
    this.hue = 0;
  }
}
defineTypes(Pellet, { x: "number", y: "number", hue: "number" });

class GameState extends Schema {
  constructor() {
    super();
    this.players = new MapSchema();
    this.pellets = new MapSchema();
  }
}
defineTypes(GameState, {
  players: { map: Player },
  pellets: { map: Pellet }
});

let pelletSeq = 0;

// --- Комната ---
class GameRoom extends Room {
  maxClients = 20;

  onCreate() {
    this.setState(new GameState());
    this.targets = {}; // куда тянет мышь каждый игрок (локально, не шлём всем)
    this.names = {};   // имена и аватарки игроков

    for (let i = 0; i < PELLET_COUNT; i++) this.spawnPellet();

    // Игровой цикл: 20 раз в секунду
    this.setSimulationInterval((dt) => this.update(dt));

    this.onMessage("pointer", (client, data) => {
      if (this.state.players.has(client.sessionId)) {
        this.targets[client.sessionId] = { x: data.x, y: data.y };
      }
    });

    this.onMessage("respawn", (client) => {
      if (!this.state.players.has(client.sessionId)) {
        this.spawnPlayer(client.sessionId);
        const p = this.state.players.get(client.sessionId);
        p.name = this.names[client.sessionId] || "Кружок";
        p.avatar = this.names[client.sessionId + "_avatar"] || "";
      }
    });

    console.log("Комната создана:", this.roomId);
  }

  randomPoint() {
    return {
      x: 40 + Math.random() * (MAP_W - 80),
      y: 40 + Math.random() * (MAP_H - 80)
    };
  }

  spawnPellet() {
    const pellet = new Pellet();
    const pos = this.randomPoint();
    pellet.x = pos.x;
    pellet.y = pos.y;
    pellet.hue = Math.floor(Math.random() * 360);
    this.state.pellets.set("pl" + (pelletSeq++), pellet);
  }

  spawnPlayer(sessionId) {
    const player = new Player();
    const pos = this.randomPoint();
    player.x = pos.x;
    player.y = pos.y;
    player.mass = START_MASS;
    player.hue = Math.floor(Math.random() * 360);
    player.avatar = this.names[sessionId + "_avatar"] || "";
    this.state.players.set(sessionId, player);
    const t = this.randomPoint();
    this.targets[sessionId] = { x: t.x, y: t.y };
  }

  onJoin(client, options) {
    this.names[client.sessionId] = String(options.name || "Кружок").slice(0, 12);

    // Валидация аватарки: только https и не длиннее 300 символов
    let avatar = String(options.avatar || "");
    if (avatar.startsWith("https://") && avatar.length <= 300) {
      this.names[client.sessionId + "_avatar"] = avatar;
    } else {
      this.names[client.sessionId + "_avatar"] = "";
    }

    this.spawnPlayer(client.sessionId);
    const p = this.state.players.get(client.sessionId);
    p.name = this.names[client.sessionId];
    p.avatar = this.names[client.sessionId + "_avatar"];

    console.log(`+ ${this.names[client.sessionId]} (${client.sessionId})`);
  }

  onLeave(client) {
    this.state.players.delete(client.sessionId);
    delete this.targets[client.sessionId];
  }

  update(dt) {
    const step = Math.min(dt, 50) / 1000;
    const players = this.state.players;

    // 1. Движение к точке мыши
    players.forEach((player, id) => {
      const target = this.targets[id] || { x: player.x, y: player.y };
      const dx = target.x - player.x;
      const dy = target.y - player.y;
      const dist = Math.hypot(dx, dy) || 1;
      // Чем крупнее кружок, тем медленнее
      const speed = 260 / Math.pow(player.mass / START_MASS, 0.32);
      const move = Math.min(dist, speed * step);
      const r = radiusOf(player.mass);
      player.x = Math.max(r, Math.min(MAP_W - r, player.x + (dx / dist) * move));
      player.y = Math.max(r, Math.min(MAP_H - r, player.y + (dy / dist) * move));
    });

    // 2. Поедание точек
    const eatenPellets = [];
    players.forEach((player) => {
      const r = radiusOf(player.mass);
      this.state.pellets.forEach((pellet, key) => {
        if (Math.hypot(pellet.x - player.x, pellet.y - player.y) < r) {
          eatenPellets.push(key);
        }
      });
    });
    eatenPellets.forEach((key) => {
      const pellet = this.state.pellets.get(key);
      if (!pellet) return;
      // Массу получает ближайший живой кружок
      let eater = null, bestDist = Infinity;
      players.forEach((p) => {
        const d = Math.hypot(p.x - pellet.x, p.y - pellet.y);
        if (d < radiusOf(p.mass) && d < bestDist) { bestDist = d; eater = p; }
      });
      if (eater) eater.mass += 1;
      this.state.pellets.delete(key);
      this.spawnPellet(); // точка возрождается в новом месте
    });

    // 3. Поедание игроков друг другом
    const ids = Array.from(players.keys());
    const eaten = new Set();
    for (let i = 0; i < ids.length; i++) {
      const a = players.get(ids[i]);
      if (!a || eaten.has(ids[i])) continue;
      for (let j = i + 1; j < ids.length; j++) {
        const b = players.get(ids[j]);
        if (!b || eaten.has(ids[j])) continue;
        const ra = radiusOf(a.mass), rb = radiusOf(b.mass);
        const d = Math.hypot(a.x - b.x, a.y - b.y);
        // Съесть можно, если крупнее на 15% и накрыл на 50% радиуса
        if (d < ra - rb * 0.5 && a.mass > b.mass * 1.15) {
          eaten.add(ids[j]);
          a.mass += b.mass * 0.8;
        } else if (d < rb - ra * 0.5 && b.mass > a.mass * 1.15) {
          eaten.add(ids[i]);
          b.mass += a.mass * 0.8;
        }
      }
    }
    eaten.forEach((id) => {
      this.state.players.delete(id);
      delete this.targets[id];
    });
  }
}

// --- Поднимаем сервер ---
const app = express();
app.use(express.static(path.join(__dirname, "..", "public")));

const httpServer = createServer(app);
const gameServer = new ColyseusServer({
  transport: new WebSocketTransport({ server: httpServer, pingInterval: 6000 })
});

gameServer.define("game", GameRoom);

// Порт берём из окружения: так работает Render и другие хостинги,
// а локально по-прежнему 2567
const PORT = process.env.PORT || 2567;
gameServer.listen(PORT, () => {
  console.log(`Сервер запущен на порту ${PORT}`);
});
