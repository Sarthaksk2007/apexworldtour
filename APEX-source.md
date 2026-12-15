# APEX World Tour

Copy the entire block into index.html. Only the HTML file is needed to play.

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta
      name="viewport"
      content="width=device-width, initial-scale=1, user-scalable=no"
    />
    <title>APEX / World Tour</title>
    <style>
      * {
        box-sizing: border-box;
      }
      body {
        margin: 0;
        overflow: hidden;
        background: #0c1116;
        color: #faf8ef;
        font: 600 15px system-ui;
        touch-action: none;
        user-select: none;
      }
      canvas {
        display: block;
      }
      #view {
        position: fixed;
        inset: 0;
        width: 100%;
        height: 100%;
      }
      #menu {
        position: fixed;
        inset: 0;
        padding: 4vh 5vw;
        overflow: auto;
        background: #10151af9;
        touch-action: pan-y;
      }
      #menu.hero {
        background: linear-gradient(90deg, #0a1017e6, transparent 75%);
      }
      #menu.overlay {
        background: #080f18bc;
      }
      [hidden] {
        display: none !important;
      }
      header,
      footer,
      .row {
        display: flex;
        align-items: center;
        gap: 10px;
        flex-wrap: wrap;
      }
      header {
        justify-content: space-between;
        margin-bottom: 4vh;
      }
      .logo {
        font: italic 1000 29px Arial;
        letter-spacing: -2px;
      }
      .logo i,
      b,
      small {
        color: #ff7039;
      }
      small {
        font-size: 12px;
        letter-spacing: 2px;
        text-transform: uppercase;
      }
      h1,
      h2,
      h3,
      p {
        margin: 0 0 16px;
      }
      h1,
      h2 {
        font: italic 1000 clamp(34px, 5vw, 78px)/0.95 Arial;
        letter-spacing: -0.055em;
        text-transform: uppercase;
      }
      h1 {
        font-size: clamp(65px, 10vw, 166px);
      }
      p {
        color: #c3ccd3;
        line-height: 1.6;
      }
      button,
      select {
        font: inherit;
        color: inherit;
        background: #263039;
        border: 1px solid #ffffff18;
        border-radius: 8px;
        padding: 12px 17px;
        cursor: pointer;
      }
      button:hover,
      button:focus-visible,
      .chosen {
        border-color: #ff743f;
        background: #394452;
      }
      button:disabled {
        opacity: 0.42;
        cursor: default;
      }
      .go {
        background: #ff6026;
        color: #130e08;
        font-weight: 900;
        border: 0;
        padding: 15px 28px;
      }
      .go:hover {
        background: #ff9360;
      }
      .grid {
        display: grid;
        grid-template-columns: repeat(3, minmax(0, 1fr));
        gap: 14px;
      }
      .card,
      article {
        background: #1b242e;
        border-radius: 14px;
        text-align: left;
        padding: 20px;
      }
      .card canvas {
        width: 100%;
        height: clamp(85px, 17vh, 210px);
        object-fit: contain;
        margin: 8px auto;
      }
      .card h3 {
        font-size: clamp(16px, 1.6vw, 26px);
      }
      article {
        max-width: 640px;
        margin: 3vh auto;
      }
      .hero article {
        margin: 0;
        width: min(40vw, 460px);
        background: #121c26e8;
      }
      .hero:has(.home) header button {
        display: none;
      }
      .home {
        margin-top: 13vh;
        width: 43%;
      }
      .home .go {
        font-size: 19px;
        min-width: 210px;
      }
      label,
      .line {
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 8px;
        margin: 8px 0;
      }
      footer {
        margin-top: 20px;
      }
      .paint {
        padding: 0;
        width: 29px;
        height: 29px;
        border-radius: 50%;
        border: 3px solid #ffffff28;
      }
      .paint.chosen {
        outline: 2px solid white;
      }
      progress {
        accent-color: #ff7238;
        width: 48%;
      }
      .compact button {
        padding: 7px 10px;
      }
      .compact {
        font-size: 13px;
      }
      #hud,
      #photo,
      #replay {
        position: fixed;
        inset: 0;
        pointer-events: none;
      }
      #hud button,
      #photo button,
      #replay button {
        pointer-events: auto;
      }
      #stats,
      #gauge,
      #map,
      #mirror,
      .dock {
        position: absolute;
        padding: 12px;
        background: #0c131ee6;
        border-radius: 12px;
        font-variant-numeric: tabular-nums;
      }
      #stats {
        left: 2%;
        top: 3%;
        line-height: 1.6;
      }
      #map {
        right: 2%;
        top: 3%;
        width: min(24vw, 220px);
      }
      #mirror {
        top: 2%;
        left: 35%;
        width: 30%;
        padding: 3px;
      }
      #gauge {
        bottom: 4%;
        right: 3%;
        min-width: 188px;
      }
      strong {
        font: italic 900 46px Arial;
      }
      #gauge progress {
        width: 100%;
        accent-color: #21e6ff;
      }
      #center {
        position: absolute;
        top: 38%;
        width: 100%;
        text-align: center;
        font: italic 1000 12vw Arial;
        text-shadow: 0 5px 20px #000;
      }
      .dock {
        bottom: 4%;
        left: 50%;
        transform: translateX(-50%);
        width: max-content;
        max-width: 98%;
      }
      #touch {
        display: none;
        position: absolute;
        bottom: 1%;
        width: 100%;
        padding: 6px;
        gap: 5px;
      }
      #touch button {
        padding: 16px 3vw;
        background: #111e30cc;
      }
      #notice {
        position: fixed;
        bottom: 15%;
        left: 50%;
        transform: translateX(-50%);
        background: #ff6827;
        color: #121212;
        border-radius: 10px;
        padding: 12px;
        pointer-events: none;
      }
      #rush {
        position: absolute;
        inset: 0;
        background: repeating-conic-gradient(
          transparent 0deg 5deg,
          #d9ffff99 5.2deg,
          transparent 5.5deg 9deg
        );
        mask-image: radial-gradient(ellipse, transparent 50%, black 100%);
        animation: pulse 0.13s infinite alternate;
      }
      @keyframes pulse {
        to {
          opacity: 0.4;
          transform: scale(1.1);
        }
      }
      @media (any-pointer: coarse) {
        #touch {
          display: flex;
        }
        #gauge {
          bottom: 78px;
        }
      }
      @media (max-width: 750px) {
        .grid {
          grid-template-columns: 1fr 1fr;
        }
        .hero article {
          width: 100%;
          margin-top: 32vh;
        }
        .home {
          width: 100%;
          margin-top: 35vh;
        }
        h1 {
          font-size: 54px;
        }
        .card,
        article {
          padding: 12px;
        }
        #stats,
        #gauge {
          font-size: 11px;
          padding: 7px;
        }
        strong {
          font-size: 27px;
        }
        #gauge {
          min-width: 126px;
        }
        #mirror {
          top: 29%;
          left: 37%;
          width: 42%;
        }
        button {
          padding: 9px;
        }
        .home p {
          display: none;
        }
      }
      @media (max-height: 500px) {
        #menu {
          padding: 2vh 3vw;
        }
        .home {
          margin-top: 3vh;
          width: 48%;
        }
        .home h1 {
          font-size: 48px;
        }
        .home p {
          display: none;
        }
        .hero article {
          margin: 0;
          width: 48%;
        }
        #stats,
        #gauge {
          font-size: 11px;
        }
        #map {
          width: 120px;
        }
        strong {
          font-size: 24px;
        }
      }
    </style>
  </head>
  <body>
    <canvas id="view"></canvas>
    <div id="hud" hidden>
      <div id="rush" hidden></div>
      <div id="stats"></div>
      <canvas id="map" width="320" height="210"></canvas
      ><canvas id="mirror" width="384" height="100" hidden></canvas>
      <div id="gauge"></div>
      <div id="center"></div>
      <div id="touch">
        <button data-key="left">◀</button><button data-key="right">▶</button
        ><button onclick="game.pause()">Ⅱ</button
        ><button style="margin-left: auto" data-key="drift">SLIDE</button
        ><button data-key="nitro">N₂O</button
        ><button data-key="brake">STOP</button
        ><button data-key="gas">GAS</button>
      </div>
    </div>
    <div id="photo" hidden>
      <div class="dock row">
        Drag to orbit · Scroll to zoom<button onclick="game.snap()">
          Save PNG</button
        ><button onclick="game.photo()">Resume</button>
      </div>
    </div>
    <div id="replay" hidden>
      <div class="dock row">
        <small>Replay</small
        ><button onclick="game.orbit = !game.orbit">Chase / Orbit</button
        ><button onclick="menu.results()">Results</button>
      </div>
    </div>
    <div id="menu">
      Loading APEX… Check your internet connection and WebGL if this message
      stays.
    </div>
    <div id="notice" hidden></div>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <script>
      "use strict";
      // Race data. Points are [x,z,height], with optional height.
      const CONFIG = {
        step: 1 / 60,
        ai: 5,
        gates: 12,
        reverse: 14,
        turn: 1.95,
        drag: 0.00185,
        laps: 3,
        boost: 1.28,
        points: [10, 8, 6, 4, 2, 1],
        quality: [
          [0.68, 0, 18],
          [1, 512, 36],
          [1.5, 1024, 64],
        ],
        keys: {
          gas: "KeyW",
          brake: "KeyS",
          left: "KeyA",
          right: "KeyD",
          drift: "Space",
          nitro: "ShiftLeft",
          camera: "KeyC",
          pause: "KeyP",
          reset: "KeyR",
          mute: "KeyM",
          photo: "KeyF",
          mirror: "KeyB",
        },
      };
      const TRACKS = [
        {
          name: "Sunny Circuit",
          difficulty: "Easy",
          width: 18,
          laps: 3,
          scenery: "meadow",
          weather: "Clear",
          ambient: 1.06,
          map: "#bdff63",
          sky: "#4099ed",
          fog: "#fff1cf",
          ground: "#74ad50",
          road: "#414957",
          points: [
            [0, 140],
            [125, 140],
            [213, 66],
            [180, -28],
            [113, -110],
            [10, -160],
            [-90, -110],
            [-126, -34],
            [-218, 30],
            [-185, 122],
            [-100, 140],
          ],
        },
        {
          name: "Desert Canyon",
          difficulty: "Normal",
          width: 15,
          laps: 3,
          scenery: "sand",
          weather: "Clear",
          ambient: 1.14,
          map: "#ff9944",
          sky: "#50b1dd",
          fog: "#ffcd92",
          ground: "#df9551",
          road: "#554641",
          points: [
            [0, 155],
            [225, 155],
            [266, 117],
            [225, 76],
            [-110, 70],
            [-156, 20],
            [-110, -28],
            [194, -36],
            [239, -87],
            [189, -143],
            [-205, -140],
            [-264, -36],
            [-230, 121],
            [-130, 155],
          ],
        },
        {
          name: "Neon City Night",
          difficulty: "Hard",
          width: 14,
          laps: 3,
          scenery: "city",
          weather: "Night",
          ambient: 0.72,
          map: "#fe56ef",
          sky: "#15152f",
          fog: "#523682",
          ground: "#17182e",
          road: "#26263f",
          points: [
            [0, 152],
            [145, 152],
            [201, 104],
            [199, -85],
            [154, -137],
            [45, -136],
            [0, -80],
            [-58, -77],
            [-111, -151],
            [-185, -122],
            [-209, 32],
            [-145, 140],
            [-72, 152],
          ],
        },
        {
          name: "Alpine Mountain Pass",
          difficulty: "Hard",
          width: 13,
          laps: 2,
          scenery: "snow",
          weather: "Fog",
          ambient: 1.03,
          map: "#a5dfff",
          sky: "#7199bb",
          fog: "#dbeafb",
          ground: "#dce9f5",
          road: "#495665",
          points: [
            [0, 172, 5],
            [157, 172, 12],
            [221, 127, 22],
            [151, 79, 30],
            [-87, 72, 48],
            [-134, 24, 50],
            [-88, -18, 45],
            [128, -22, 29],
            [185, -79, 21],
            [123, -147, 18],
            [-165, -149, 12],
            [-231, -75, 7],
            [-218, 91, 3],
            [-132, 171, 4],
          ],
        },
        {
          name: "Tropical Coast",
          difficulty: "Normal",
          width: 16,
          laps: 3,
          scenery: "beach",
          weather: "Clear",
          ambient: 1.18,
          map: "#41ffe0",
          sky: "#16bde9",
          fog: "#fff8db",
          ground: "#ffe0a3",
          road: "#52616b",
          points: [
            [0, 154],
            [124, 140],
            [214, 62],
            [163, -25],
            [137, -130],
            [41, -164],
            [-63, -111],
            [-185, -117],
            [-222, -24],
            [-134, 50],
            [-104, 132],
          ],
        },
        {
          name: "Figure-8 Speedway",
          difficulty: "Hard",
          width: 16,
          laps: 3,
          scenery: "bridge",
          weather: "Clear",
          ambient: 1,
          map: "#ffdc54",
          sky: "#945fa1",
          fog: "#ffbb8d",
          ground: "#547e65",
          road: "#393d4b",
          points: [
            [-165, 122],
            [-77, 65, 7],
            [0, 0, 15],
            [83, -69, 7],
            [174, -128],
            [245, -85],
            [252, 45],
            [180, 123],
            [85, 72],
            [0, 0],
            [-84, -71],
            [-179, -126],
            [-256, -54],
            [-246, 61],
          ],
        },
      ];
      const CARS = [
        {
          name: "Raging Bull",
          shape: "wedge",
          color: 0,
          max: 76,
          accel: 27,
          grip: 10,
          brake: 39,
          mass: 1,
          price: 0,
          sound: ["sawtooth", 86, 420],
        },
        {
          name: "Prancing Red",
          shape: "round",
          color: 1,
          max: 74,
          accel: 26,
          grip: 11,
          brake: 42,
          mass: 0.97,
          price: 0,
          sound: ["triangle", 99, 465],
        },
        {
          name: "Hyper Veyron",
          shape: "wing",
          color: 2,
          max: 91,
          accel: 29,
          grip: 8,
          brake: 44,
          mass: 1.3,
          price: 450,
          sound: ["sawtooth", 42, 244],
        },
        {
          name: "Stuttgart GT",
          shape: "coupe",
          color: 3,
          max: 71,
          accel: 25,
          grip: 14,
          brake: 45,
          mass: 0.95,
          price: 280,
          sound: ["square", 65, 315],
        },
        {
          name: "Swedish Phantom",
          shape: "jet",
          color: 4,
          max: 85,
          accel: 28,
          grip: 11,
          brake: 39,
          mass: 0.92,
          price: 520,
          sound: ["triangle", 70, 415],
        },
        {
          name: "British Racer",
          shape: "gt",
          color: 5,
          max: 72,
          accel: 24,
          grip: 10,
          brake: 40,
          mass: 1.03,
          price: 0,
          sound: ["triangle", 51, 255],
        },
        {
          name: "Muscle Beast",
          shape: "muscle",
          color: 6,
          max: 73,
          accel: 36,
          grip: 7,
          brake: 37,
          mass: 1.15,
          price: 230,
          sound: ["sawtooth", 32, 154],
        },
        {
          name: "Electric Bolt",
          shape: "ev",
          color: 7,
          max: 81,
          accel: 42,
          grip: 12,
          brake: 46,
          mass: 1.1,
          price: 620,
          sound: ["sine", 155, 930],
        },
      ];
      const UPGRADES = {
        engine: [60, 120, 200],
        tires: [50, 100, 170],
        brakes: [40, 80, 140],
      };
      const paints = [
          "#e1f529",
          "#ff3024",
          "#237aff",
          "#b9c7d2",
          "#fffaf2",
          "#0e835c",
          "#23252d",
          "#00eaff",
        ],
        modes = ["Quick Race", "Time Trial", "Championship", "Drift Challenge"],
        weather = ["Clear", "Rain", "Fog", "Night", "Random"],
        levels = ["Easy", "Normal", "Hard"];
      const $ = (id) => document.getElementById(id),
        T = window.THREE,
        V = (...v) => new T.Vector3(...v),
        K = CONFIG,
        rand = Math.random,
        clamp = (x, l, h) => Math.min(h, Math.max(l, x)),
        wrap = (x, n) => ((x % n) + n) % n,
        angle = (x) => wrap(x + Math.PI, Math.PI * 2) - Math.PI;
      const time = (t) =>
        !t || !isFinite(t)
          ? "—"
          : Math.floor(Math.round(t * 100) / 6000) +
            ":" +
            ((Math.round(t * 100) % 6000) / 100).toFixed(2).padStart(5, "0");
      let timeout;
      function toast(s) {
        $("notice").textContent = s;
        $("notice").hidden = false;
        clearTimeout(timeout);
        timeout = setTimeout(() => ($("notice").hidden = true), 2300);
      }
      // Persistent player profile and shop.
      class SaveManager {
        constructor() {
          this.data = {
            coins: 0,
            owned: CARS.map((c) => !c.price),
            mods: {},
            best: {},
            awards: [],
            volume: 0.45,
            music: true,
            quality: 1,
            keys: { ...K.keys },
            car: 0,
          };
          try {
            Object.assign(
              this.data,
              JSON.parse(localStorage.getItem("apex.tour.v1") || "{}"),
            );
          } catch {
            toast("Storage unavailable · session only");
          }
        }
        save() {
          try {
            localStorage.setItem("apex.tour.v1", JSON.stringify(this.data));
          } catch {
            toast("Progress could not be saved");
          }
        }
      }
      const store = new SaveManager(),
        save = store.data;
      class AchievementManager {
        constructor() {
          this.names = [
            "Win a race on Hard",
            "Drift for 10 seconds",
            "Unlock all cars",
            "Finish a championship",
            "Set a personal best",
          ];
        }
        award(i) {
          if (!save.awards.includes(i)) {
            save.awards.push(i);
            store.save();
            toast("★ " + this.names[i]);
          }
        }
      }
      const awards = new AchievementManager();
      class Shop {
        static mods(i) {
          return (save.mods[i] ??= {
            engine: 0,
            tires: 0,
            brakes: 0,
            color: CARS[i].color,
            wheel: 0,
          });
        }
        static stats(i, player = true) {
          const c = CARS[i],
            m = player ? this.mods(i) : { engine: 0, tires: 0, brakes: 0 };
          return {
            ...c,
            max: c.max * (1 + 0.045 * m.engine),
            accel: (c.accel * (1 + 0.08 * m.engine)) / c.mass,
            grip: c.grip * (1 + 0.09 * m.tires),
            brake: (c.brake * (1 + 0.09 * m.brakes)) / c.mass,
          };
        }
        static buy(i, k) {
          let m = this.mods(i),
            price = k ? UPGRADES[k][m[k]] : CARS[i].price;
          if (
            price == null ||
            price > save.coins ||
            (!k && save.owned[i]) ||
            (k && !save.owned[i])
          )
            return;
          save.coins -= price;
          if (k) m[k]++;
          else save.owned[i] = true;
          if (CARS.every((_, j) => save.owned[j])) awards.award(2);
          store.save();
          garage.show();
        }
      }
      // Resource sharing lasts for one scene. Dispose on every scene change.
      let scene,
        camera,
        renderer,
        game,
        garage,
        menu,
        skyLight,
        sun,
        materials = new Map(),
        geos = new Map();
      function material(color, glow = false) {
        if (color?.isMaterial) return color;
        const id = color + ":" + glow;
        if (!materials.has(id))
          materials.set(
            id,
            glow
              ? new T.MeshBasicMaterial({ color })
              : new T.MeshPhongMaterial({ color, shininess: 55 }),
          );
        return materials.get(id);
      }
      function geo(key, make) {
        if (!geos.has(key)) geos.set(key, make());
        return geos.get(key);
      }
      function put(parent, g, c, x = 0, y = 0, z = 0, lit = false) {
        let o = new T.Mesh(g, material(c, lit));
        o.position.set(x, y, z);
        parent.add(o);
        return o;
      }
      function box(p, c, x, y, z, w, h, l, lit = false) {
        let o = put(
          p,
          geo("cube", () => new T.BoxGeometry()),
          c,
          x,
          y,
          z,
          lit,
        );
        o.scale.set(w, h, l);
        return o;
      }
      function oval(p, c, x, y, z, w, h, l, lit = false) {
        let o = put(
          p,
          geo("oval", () => new T.SphereGeometry(1, 16, 9)),
          c,
          x,
          y,
          z,
          lit,
        );
        o.scale.set(w, h, l);
        return o;
      }
      function surface(w, h, draw) {
        let c = document.createElement("canvas");
        c.width = w;
        c.height = h;
        draw(c.getContext("2d"));
        return new T.CanvasTexture(c);
      }
      function resetScene() {
        let trash = new Set([...materials.values(), ...geos.values()]);
        if (scene)
          scene.traverse((o) => {
            if (o.isInstancedMesh) o.dispose();
            if (o.geometry) trash.add(o.geometry);
            if (o.material) trash.add(o.material);
            if (o.shadow?.map) trash.add(o.shadow.map);
          });
        if (scene?.background?.isTexture) trash.add(scene.background);
        trash.forEach((o) => {
          o.map?.dispose?.();
          o.dispose();
        });
        materials.clear();
        geos.clear();
        scene = new T.Scene();
        camera = new T.PerspectiveCamera(
          55,
          innerWidth / innerHeight,
          0.08,
          1100,
        );
        skyLight = new T.HemisphereLight(0xffffff, 0x928b92, 1);
        sun = new T.DirectionalLight(0xfff2df, 1);
        sun.position.set(6, 12, 4);
        scene.add(sun, sun.target, skyLight);
        let [ratio, size] = K.quality[save.quality];
        renderer.setPixelRatio(Math.min(devicePixelRatio, ratio));
        renderer.setSize(innerWidth, innerHeight, false);
        renderer.shadowMap.enabled = !!size;
        sun.castShadow = !!size;
        sun.shadow.mapSize.set(size || 256, size || 256);
        Object.assign(sun.shadow.camera, {
          left: -25,
          right: 25,
          top: 25,
          bottom: -25,
        });
        sun.shadow.camera.updateProjectionMatrix();
        sun.shadow.bias = -0.0006;
      }

      // Procedural body shells use a series of transverse sections.
      class CarFactory {
        static make(i, custom = false, ghost = false) {
          const c = CARS[i],
            m = custom ? Shop.mods(i) : { color: c.color, wheel: i % 3 },
            paint = paints[m.color],
            dark = "#111923",
            glass = "#203249",
            s = c.shape,
            g = new T.Group();
          const B = (...a) => box(g, ...a),
            O = (...a) => oval(g, ...a);
          const [width, nose, roof, back, offset, len] = {
            wedge: [1.04, 0.52, 1.19, 0.92, 0.18, 1],
            round: [1, 0.66, 1.32, 0.86, 0.06, 1],
            wing: [1.08, 0.71, 1.38, 0.9, -0.06, 1],
            coupe: [0.98, 0.63, 1.49, 0.78, 0.17, 1.1],
            jet: [1.03, 0.49, 1.18, 0.73, -0.12, 1.13],
            gt: [1, 0.73, 1.35, 0.86, 0.45, 0.95],
            muscle: [1.12, 0.9, 1.42, 0.94, 0.32, 1.05],
            ev: [1.05, 0.57, 1.24, 0.79, 0, 1.3],
          }[s] || [1, 0.65, 1.3, 0.85, 0, 1];
          function shell(rows, color) {
            let v = [],
              idx = [];
            for (let [z, w, b, t] of rows) {
              let j = v.length / 3;
              for (let [x, y] of [
                [-w, b],
                [w, b],
                [w, t - 0.09],
                [w * 0.82, t],
                [-w * 0.82, t],
                [-w, t - 0.09],
              ])
                v.push(x, y, z);
              if (j)
                for (let k = 0; k < 6; k++) {
                  let a = j + k,
                    b = j + ((k + 1) % 6);
                  idx.push(a - 6, b - 6, b, b, a, a - 6);
                }
            }
            let n = v.length / 3 - 6;
            for (let k = 1; k < 5; k++)
              idx.push(0, k + 1, k, n, n + k, n + k + 1);
            let h = new T.BufferGeometry();
            h.setAttribute("position", new T.Float32BufferAttribute(v, 3));
            h.setIndex(idx);
            h.computeVertexNormals();
            put(g, h, color);
          }
          shell(
            [
              [-2.15, width * 0.87, 0.24, nose],
              [-1.48, width, 0.24, Math.max(0.78, nose)],
              [-0.68, width * 0.95, 0.22, 0.86],
              [0.86, width, 0.23, 0.86],
              [1.44, width, 0.23, 0.94],
              [2.04, width * 0.94, 0.29, back],
            ],
            paint,
          );
          B(dark, 0, 0.22, 0, width * 1.9, 0.12, 4.22);
          if (["round", "coupe", "wing", "jet"].includes(s)) {
            O(glass, 0, 0.8, offset, 0.82, roof - 0.8, len + 0.17);
            O(paint, 0, roof - 0.073, offset + 0.08, 0.54, 0.083, 0.56);
          } else {
            shell(
              [
                [offset - len - 0.3, 0.81, 0.76, 0.88],
                [offset - 0.38, 0.68, 0.77, roof],
                [offset + 0.42, 0.67, 0.77, roof],
                [offset + len, 0.83, 0.76, 0.89],
              ],
              glass,
            );
            B(s === "ev" ? dark : paint, 0, roof, offset, 1.23, 0.055, 0.84);
          }
          const accent =
            s === "jet" ? "#ff681b" : s === "ev" ? "#38ffff" : dark;
          B(accent, 0, 0.31, -2.15, 1.96, 0.08, 0.15);
          B(dark, 0, 0.47, 2.04, 1.76, 0.26, 0.08);
          const wheels = [],
            tails = [];
          for (let d of [-1, 1]) {
            if (["coupe", "round", "wing"].includes(s))
              for (let z of [-1.34, 1.34])
                O(paint, d * 0.8, 0.66, z, 0.29, 0.32, 0.76);
            B(accent, d * width, 0.31, 0, 0.09, 0.14, 1.91);
            if (s === "wedge") {
              B(dark, d * width, 0.6, 0.25, 0.026, 0.55, 0.05).rotation.x =
                0.68;
              B(dark, d * width, 0.59, 0.75, 0.05, 0.27, 0.34).rotation.x =
                0.45;
            }
            if (s === "wing") {
              O(dark, d * 1.04, 0.68, 0.63, 0.09, 0.34, 0.72);
              B(dark, d * 0.61, 1, 1.66, 0.1, 0.52, 0.16);
            }
            if (s === "muscle") {
              B("#eee6cb", d * 0.22, 0.93, -1.45, 0.19, 0.04, 1.33);
              B("#eee6cb", d * 0.22, roof + 0.04, offset, 0.19, 0.04, 0.83);
              B("#eee6cb", d * 0.22, 0.96, 1.68, 0.19, 0.04, 0.67);
            }
            if (s === "gt") B(dark, d * 0.57, 0.87, -1.22, 0.19, 0.04, 0.6);
            if (s === "jet")
              B(accent, d * 0.78, 0.85, 1.45, 0.12, 0.31, 0.7).rotation.x =
                -0.35;

            if (s === "coupe" || s === "gt")
              O("#fff6cf", d * 0.68, nose - 0.07, -2.1, 0.17, 0.14, 0.09, true);
            else
              B(
                "#c3fbff",
                d * 0.62,
                nose - 0.115,
                -2.16,
                0.44,
                0.065,
                0.045,
                true,
              ).rotation.z = d * 0.14;
            const light =
              s === "round"
                ? O(
                    "#ff3626",
                    d * 0.67,
                    back - 0.17,
                    2.06,
                    0.128,
                    0.128,
                    0.054,
                    true,
                  )
                : B(
                    "#ff2b22",
                    d * 0.59,
                    back - 0.13,
                    2.063,
                    0.55,
                    0.088,
                    0.04,
                    true,
                  );
            tails.push(light);
            B("#555965", d * 0.6, 0.35, 2.12, 0.29, 0.105, 0.1);
            for (let z of [-1.36, 1.36]) {
              let pivot = new T.Group(),
                wheel = new T.Group();
              pivot.position.set(d * (width - 0.055), 0.39, z);
              g.add(pivot);
              pivot.add(wheel);
              put(
                wheel,
                geo("tire", () =>
                  new T.CylinderGeometry(0.397, 0.397, 0.29, 20).rotateZ(
                    Math.PI / 2,
                  ),
                ),
                "#101114",
              );
              let rim = put(
                wheel,
                geo("rim", () =>
                  new T.CylinderGeometry(0.285, 0.285, 0.302, 20).rotateZ(
                    Math.PI / 2,
                  ),
                ),
                ["#444b50", "#d59a46", "#dce4ea"][m.wheel],
              );
              const count = [3, 5, 2][m.wheel];
              for (let j = 0; j < count; j++)
                box(
                  wheel,
                  m.wheel ? "#131925" : "#c8d1da",
                  d * 0.156,
                  0,
                  0,
                  0.025,
                  0.52,
                  m.wheel === 2 ? 0.12 : 0.044,
                ).rotation.x = (j * Math.PI) / count;
              wheels.push({ pivot, wheel, z });
            }
          }
          if (s === "wing") {
            B(dark, 0, 1.28, 1.72, 2.47, 0.115, 0.53);
            let arch = put(
              g,
              geo(
                "arch",
                () => new T.TorusGeometry(0.225, 0.043, 6, 16, Math.PI),
              ),
              "#d3e7f6",
              0,
              0.46,
              -2.18,
            );
            B(dark, 0, 0.46, -2.16, 0.41, 0.32, 0.04);
          }
          if (s === "muscle") B(dark, 0, 1, -1.23, 0.61, 0.17, 0.57);
          if (s === "round") B(dark, 0, 0.98, 1.83, 1.83, 0.068, 0.22);
          if (s === "ev") {
            B("#96ffff", 0, 0.48, -2.19, 1.77, 0.067, 0.03, true);
            B("#3bffff", 0, 0.67, 2.1, 1.86, 0.058, 0.03, true);
          }
          if (s === "coupe") O(paint, 0, 0.8, 1.46, 0.84, 0.26, 0.61);
          const scars = new T.Group();
          g.add(scars);
          scars.visible = false;
          for (let j = 0; j < 6; j++)
            box(
              scars,
              "#d9d8cc",
              -0.68 + j * 0.084,
              0.57,
              2.11,
              0.022,
              0.27,
              0.02,
            ).rotation.z = -0.58;
          const brake = box(
            g,
            "#ff2414",
            0,
            back - 0.13,
            2.08,
            0.61,
            0.065,
            0.037,
            true,
          );
          brake.visible = false;
          let translucent = new T.MeshBasicMaterial({
            color: 0x71efff,
            transparent: true,
            opacity: 0.26,
            depthWrite: false,
          });
          g.traverse((o) => {
            if (o.isMesh) {
              o.castShadow = !ghost;
              if (ghost) o.material = translucent;
            }
          });
          if (!ghost) translucent.dispose();
          g.userData = { wheels, scars, brake, tails };
          scene.add(g);
          return g;
        }
      }
      // Sample by arc length in three dimensions. Never project onto a nearest crossing.
      class TrackBuilder {
        constructor(d, preview = false) {
          this.d = d;
          this.w = d.width / 2;
          this.limit = this.w + 2.4;
          const path = new T.CatmullRomCurve3(
            d.points.map(([x, z, y = 0]) => V(x, y, z)),
            true,
          );
          path.arcLengthDivisions = 4000;
          this.L = path.getLength();
          this.n = Math.ceil(this.L / 1.5);
          this.p = path.getSpacedPoints(this.n);
          this.yaw = this.p.map((p, i) => {
            let v = this.p[(i + 1) % this.n]
              .clone()
              .sub(this.p[wrap(i - 1, this.n)]);
            return Math.atan2(-v.x, -v.z);
          });
          let bounds = new T.Box3().setFromPoints(this.p),
            size = bounds.getSize(V());
          this.mid = bounds.getCenter(V());
          this.scale = Math.min(284 / size.x, 174 / size.z);
          if (!preview) this.build();
        }
        u(s) {
          return (wrap(s, this.L) * this.n) / this.L;
        }
        dir(s) {
          let u = this.u(s),
            i = Math.floor(u) % this.n;
          return this.yaw[i] + angle(this.yaw[i + 1] - this.yaw[i]) * (u % 1);
        }
        at(s, x = 0) {
          let u = this.u(s),
            i = Math.floor(u) % this.n,
            a = this.dir(s),
            p = this.p[i].clone().lerp(this.p[i + 1], u % 1);
          p.x += Math.cos(a) * x;
          p.z -= Math.sin(a) * x;
          return p;
        }
        pitch(s) {
          return Math.asin(
            clamp((this.at(s + 2).y - this.at(s - 2).y) / 4, -1, 1),
          );
        }
        xy(p) {
          return [
            160 + (p.x - this.mid.x) * this.scale,
            105 + (p.z - this.mid.z) * this.scale,
          ];
        }
        map(canvas, cars = []) {
          const m = canvas.getContext("2d");
          m.clearRect(0, 0, 320, 210);
          m.lineJoin = "round";
          m.beginPath();
          for (let p of this.p) m.lineTo(...this.xy(p));
          m.strokeStyle = "#080e15";
          m.lineWidth = 14;
          m.stroke();
          m.strokeStyle = this.d.map;
          m.lineWidth = 6;
          m.stroke();
          const dot = (p, col, r) => {
            m.beginPath();
            m.arc(...this.xy(p), r, 0, 7);
            m.fillStyle = col;
            m.fill();
            m.strokeStyle = "#0d1420";
            m.lineWidth = 2;
            m.stroke();
          };
          dot(this.p[0], "white", 6);
          for (let c of [...cars].reverse())
            if (c.root.visible)
              dot(c.root.position, c.id ? "#ff8753" : "#fff", c.id ? 5 : 8);
        }
        build() {
          const d = this.d,
            w = this.w,
            city = d.scenery === "city",
            beach = d.scenery === "beach",
            alpine = d.scenery === "snow";
          let floor = put(
            scene,
            new T.PlaneGeometry(1800, 1800),
            beach ? "#1398bb" : d.ground,
            0,
            beach ? -1 : -0.23,
          );
          floor.rotation.x = -Math.PI / 2;
          const strip = (a, b, h, j, col, alt, glow = false) => {
            let pos = [],
              rgb = [];
            for (let i = 0; i < this.n; i++) {
              let c = new T.Color(alt && Math.floor(i / 2) % 2 ? alt : col);
              for (let [k, x, y] of [
                [i, a, h],
                [i, b, j],
                [i + 1, a, h],
                [i, b, j],
                [i + 1, b, j],
                [i + 1, a, h],
              ]) {
                let q = this.at((k * this.L) / this.n, x);
                pos.push(q.x, q.y + y, q.z);
                rgb.push(c.r, c.g, c.b);
              }
            }
            let g = new T.BufferGeometry();
            g.setAttribute("position", new T.Float32BufferAttribute(pos, 3));
            g.setAttribute("color", new T.Float32BufferAttribute(rgb, 3));
            g.computeVertexNormals();
            let m = new (glow ? T.MeshBasicMaterial : T.MeshPhongMaterial)({
              side: T.DoubleSide,
              vertexColors: true,
            });
            let o = put(scene, g, m);
            o.receiveShadow = true;
            return m;
          };
          this.asphalt = strip(-w, w, 0, 0, d.road);
          for (let sign of [-1, 1]) {
            let edge = w + 3.6;
            strip(
              sign * w,
              sign * (w + 0.65),
              0,
              0.06,
              city ? "#25eaff" : "#f44b39",
              city ? "#fb46ec" : "#fff8e2",
              city,
            );
            strip(sign * (w + 0.65), sign * edge, 0, 0, d.ground);
            strip(
              sign * edge,
              sign * edge,
              -0.55,
              1.04,
              city ? "#161328" : "#374155",
              "#576270",
            );
            strip(
              sign * edge,
              sign * (edge + 0.24),
              1.04,
              1.04,
              d.map,
              null,
              true,
            );
            if (alpine || beach)
              strip(
                sign * edge,
                sign * (edge + (beach ? 19 : 10)),
                0,
                beach ? -1.2 : -5,
                d.ground,
              );
            if (alpine)
              strip(sign * (edge + 10), sign * (edge + 10), -5, -62, d.ground);
          }
          if (d.scenery === "bridge")
            strip(-w - 3.6, w + 3.6, -0.48, -0.48, "#353747");
          const grid = surface(280, 40, (c) => {
            for (let x = 0; x < 28; x++)
              for (let y = 0; y < 4; y++) {
                c.fillStyle = (x + y) % 2 ? "#fff" : "#111";
                c.fillRect(x * 10, y * 10, 10, 10);
              }
          });
          let start = put(
            scene,
            new T.PlaneGeometry(d.width, 2),
            new T.MeshBasicMaterial({ map: grid }),
          );
          start.position.copy(this.at(0));
          start.position.y += 0.045;
          start.rotation.set(
            this.pitch(0) - Math.PI / 2,
            this.dir(0),
            0,
            "YXZ",
          );
          this.scenery();
        }
        scenery() {
          let d = this.d,
            s = d.scenery,
            spots = [],
            rows = {};
          const batch = (name, g, color, p, w, h, l, rz = 0) => {
            let row = (rows[name] ??= { g, color, items: [] });
            let o = new T.Object3D();
            o.position.copy(p);
            o.scale.set(w, h, l);
            o.rotation.z = rz;
            o.updateMatrix();
            row.items.push(o.matrix);
          };
          let cube = geo("cube", () => new T.BoxGeometry()),
            cone = geo("cone", () => new T.ConeGeometry(1, 1, 7)),
            rock = geo("rock", () => new T.DodecahedronGeometry(1)),
            cyl = geo("tube", () => new T.CylinderGeometry(1, 1, 1, 7));
          let windows = new T.MeshBasicMaterial({
            map: surface(128, 256, (c) => {
              c.fillStyle = "#171934";
              c.fillRect(0, 0, 128, 256);
              for (let x = 2; x < 128; x += 12)
                for (let y = 3; y < 256; y += 12) {
                  c.fillStyle =
                    rand() > 0.5
                      ? "#3b3868"
                      : rand() > 0.5
                        ? "#50dcee"
                        : "#ff78ce";
                  c.fillRect(x, y, 7, 6);
                }
            }),
          });
          if (s !== "city") {
            windows.map.dispose();
            windows.dispose();
          }
          for (let j = 0; j < 480; j++) {
            let a = (j * this.L) / 480,
              side = j % 2 ? 1 : -1,
              spot = this.at(
                a,
                side * (this.w + 5 + rand() * (s === "beach" ? 11 : 62)),
              );
            if (
              this.p.some(
                (q) =>
                  (q.x - spot.x) ** 2 + (q.z - spot.z) ** 2 < (this.w + 5) ** 2,
              )
            )
              continue;
            if (s !== "beach") spot.y = -0.3;
            if (s === "snow") {
              // Keep tree roots on the mountain verge or the valley floor.
              let verge = this.at(a, side * (this.w + 5.8));
              if (
                j % 3 &&
                this.p.every(
                  (q) =>
                    (q.x - verge.x) ** 2 + (q.z - verge.z) ** 2 >
                    (this.w + 4) ** 2,
                )
              ) {
                spot = verge;
                spot.y -= 1.15;
              }
            }
            const P = (y, x = 0, z = 0) => spot.clone().add(V(x, y, z)),
              h = 5 + rand() * 9;
            if (s === "city") {
              if (
                j % 3 === 0 &&
                this.p.every(
                  (q) =>
                    (q.x - spot.x) ** 2 + (q.z - spot.z) ** 2 >
                    (this.w + 12) ** 2,
                )
              ) {
                let H = h * 5;
                batch("tower", cube, windows, P(H / 2), 11, H, 11);
              }
              if (j % 6 < 2) {
                spot = this.at(a, side * (this.w + 4));
                batch("pole", cube, "#39405a", P(4), 0.18, 8, 0.18);
                batch(
                  "lamp",
                  cube,
                  material("#91fdff", true),
                  P(8),
                  1.8,
                  0.3,
                  1.8,
                );
              }
            } else if (s === "sand") {
              if (j % 3)
                batch(
                  "rock",
                  rock,
                  "#a65332",
                  P(1),
                  h * 0.34,
                  h * 0.76,
                  h * 0.36,
                  rand() * 0.3,
                );
              else {
                batch("cactus", cyl, "#418453", P(2.5), 0.45, 5, 0.45);
                batch(
                  "cactus",
                  cyl,
                  "#418453",
                  P(2.7, 0.87),
                  0.29,
                  2,
                  0.29,
                  -0.9,
                );
                batch("cactus", cyl, "#418453", P(4, 1.6), 0.29, 2, 0.29);
              }
            } else if (s === "beach") {
              if (j % 4) continue;
              batch("palm", cyl, "#955937", P(h / 2 - 1), 0.32, h + 2, 0.32);
              for (let k = 0; k < 6; k++) {
                let theta = (k * Math.PI) / 3;
                batch(
                  "leaves",
                  rock,
                  "#34934f",
                  P(h, 1.7 * Math.cos(theta), 1.7 * Math.sin(theta)),
                  2.7,
                  0.39,
                  0.94,
                  0.14,
                );
                let mat = rows.leaves.items.at(-1),
                  pos = V().setFromMatrixPosition(mat);
                mat
                  .premultiply(new T.Matrix4().makeRotationY(-theta))
                  .setPosition(pos);
              }
            } else {
              if (s === "snow" && j % 3 === 0) {
                batch("peak", cone, "#b0c4d8", P(-18), 11, 45, 11);
                continue;
              }
              if (s === "snow" && j % 2) continue;
              batch("trunk", cyl, "#724839", P(-2), 0.37, 12, 0.37);
              batch(
                "pine",
                cone,
                "#18644e",
                P(h * 0.55),
                h * 0.26,
                h,
                h * 0.26,
              );
              if (s === "snow")
                batch(
                  "snow",
                  cone,
                  "#f3faff",
                  P(h * 0.76),
                  h * 0.17,
                  h * 0.62,
                  h * 0.17,
                );
            }
          }
          if (s === "bridge")
            for (let x of [-47, 47]) {
              let p = this.p.reduce((a, b) =>
                Math.abs(b.x - x) + Math.abs(b.z + x * 0.84) <
                Math.abs(a.x - x) + Math.abs(a.z + x * 0.84)
                  ? b
                  : a,
              );
              batch(
                "support",
                cube,
                "#a4a6ab",
                V(p.x, p.y / 2, p.z),
                5,
                p.y,
                5,
              );
            }
          for (let { g, color, items } of Object.values(rows)) {
            let o = new T.InstancedMesh(g, material(color), items.length);
            items.forEach((m, i) => o.setMatrixAt(i, m));
            scene.add(o);
          }
        }
      }

      // Weather, light cycle and procedural audio.
      class WeatherSystem {
        constructor(track, kind, cycle, root) {
          this.kind = kind;
          this.cycle = cycle;
          this.d = track.d;
          this.wet = kind === "Rain";
          this.grip = this.wet ? 0.72 : 1;
          let d = this.d;
          this.base = new T.Color(d.fog);
          this.night = new T.Color("#111331");
          let sky = surface(4, 256, (c) => {
            let g = c.createLinearGradient(0, 0, 0, 256);
            g.addColorStop(0, this.wet ? "#435366" : d.sky);
            g.addColorStop(0.58, d.fog);
            g.addColorStop(1, d.ground);
            c.fillStyle = g;
            c.fillRect(0, 0, 4, 256);
          });
          this.dome = put(
            scene,
            new T.SphereGeometry(790, 24, 16),
            new T.MeshBasicMaterial({
              map: sky,
              side: T.BackSide,
              fog: false,
              depthWrite: false,
            }),
          );
          this.dome.renderOrder = -10;
          scene.fog = new T.FogExp2(
            d.fog,
            kind === "Fog" ? 0.016 : this.wet ? 0.008 : 0.0042,
          );
          if (this.wet || d.scenery === "city") {
            track.asphalt.shininess = 82;
            track.asphalt.specular.setHex(0xcceeff);
            track.asphalt.color.setScalar(0.83);
            // Tapered highlights follow the asphalt and catch the neon kerbs.
            const sheen = new T.MeshBasicMaterial({
              vertexColors: true,
              transparent: true,
              opacity: 0.29,
              depthWrite: false,
              side: T.DoubleSide,
              blending: T.AdditiveBlending,
            });
            let vertices = [],
              colors = [];
            for (let i = 0; i < track.n; i++) {
              let sign = i % 2 ? 1 : -1,
                x = sign * (track.w - 0.1 - rand() * 2.4),
                w = 0.04 + rand() * 0.24,
                len = rand() * 6;
              let col = new T.Color(
                d.scenery === "city"
                  ? i % 4 < 2
                    ? "#dc54fc"
                    : "#55deef"
                  : "#96aaca",
              );
              for (let [ds, dx, k] of [
                [0, -w, 1],
                [0, w, 1],
                [len, -sign * 0.65, 0],
              ]) {
                let q = track.at((i * track.L) / track.n + ds, x + dx);
                vertices.push(q.x, q.y + 0.018, q.z);
                colors.push(col.r * k, col.g * k, col.b * k);
              }
            }
            let streaks = new T.BufferGeometry();
            streaks.setAttribute(
              "position",
              new T.Float32BufferAttribute(vertices, 3),
            );
            streaks.setAttribute(
              "color",
              new T.Float32BufferAttribute(colors, 3),
            );
            put(scene, streaks, sheen);
          }
          this.head = new T.SpotLight(0xfff9d6, 2, 66, 0.47, 0.42, 1);
          this.head.position.set(0, 1.2, -1.9);
          this.head.target.position.set(0, 0, -21);
          root.add(this.head, this.head.target);
          if (this.wet || d.scenery === "snow") {
            let array = new Float32Array([200, 580, 1200][save.quality] * 3);
            for (let i = 0; i < array.length; i++) array[i] = rand() * 46 - 23;
            let buf = new T.BufferGeometry();
            buf.setAttribute("position", new T.BufferAttribute(array, 3));
            this.drops = new T.Points(
              buf,
              new T.PointsMaterial({
                color: 0xe5f6ff,
                size: this.wet ? 0.085 : 0.17,
                transparent: true,
                opacity: 0.82,
              }),
            );
            scene.add(this.drops);
          }
        }
        update(t, p, dt) {
          let night = this.kind === "Night" ? 1 : 0;
          if (this.cycle) night = 0.5 + (night - 0.5) * Math.cos(t * 0.084);
          skyLight.intensity = this.d.ambient * (1 - 0.43 * night);
          sun.intensity = (this.wet ? 0.55 : 0.96) * (1 - 0.81 * night);
          this.head.intensity = 0.25 + night * 4 + (this.wet ? 1 : 0);
          this.dome.position.copy(camera.position);
          this.dome.material.color.setRGB(
            1 - night * 0.91,
            1 - night * 0.91,
            1 - night * 0.75,
          );
          scene.fog.color.copy(this.base).lerp(this.night, night * 0.85);
          sun.target.position.copy(p);
          sun.position.copy(p).add(V(19, 44, 13));
          if (this.drops) {
            this.drops.position.copy(p);
            let attr = this.drops.geometry.attributes.position;
            for (let i = 1; i < attr.array.length; i += 3)
              attr.array[i] =
                wrap(attr.array[i] - dt * (this.wet ? 27 : 3) + 8, 32) - 8;
            attr.needsUpdate = true;
          }
        }
      }
      class AudioManager {
        start() {
          try {
            if (!this.ctx) {
              let a = (this.ctx = new AudioContext());
              this.out = a.createGain();
              this.out.connect(a.destination);
              this.motor = this.tone(70, 0, 0);
              this.skid = this.tone(800, 0, 0, "triangle");
            }
            this.ctx.resume();
          } catch {
            this.ctx = null;
          }
        }
        tone(f, v, d, type = "sine") {
          if (!this.ctx) return;
          let a = this.ctx,
            o = a.createOscillator(),
            g = a.createGain();
          o.frequency.value = f;
          o.type = type;
          o.connect(g);
          g.connect(this.out);
          g.gain.value = v;
          o.start();
          if (d) {
            g.gain.exponentialRampToValueAtTime(0.0001, a.currentTime + d);
            o.stop(a.currentTime + d);
          }
          return { o, g };
        }
        hit() {
          if (this.ctx && this.ctx.currentTime > (this.next || 0)) {
            this.tone(72, 0.6, 0.22, "triangle");
            this.next = this.ctx.currentTime + 0.2;
          }
        }
        update() {
          if (!this.ctx) return;
          let a = this.ctx,
            t = a.currentTime,
            p = game.player,
            active = game.state === "race";
          this.out.gain.value = this.muted ? 0 : save.volume;
          const [wave, lo, hi] = CARS[save.car].sound;
          let speed = active ? Math.abs(p.v) / p.stats.max : 0;
          if (this.motor.o.type !== wave) this.motor.o.type = wave;
          this.motor.o.frequency.setTargetAtTime(
            lo + (hi - lo) * speed,
            t,
            0.05,
          );
          this.motor.g.gain.setTargetAtTime(
            active ? (wave === "sine" ? 0.027 : 0.074) : 0,
            t,
            0.04,
          );
          this.skid.g.gain.setTargetAtTime(
            active && p.drifting ? 0.095 : 0,
            t,
            0.04,
          );
          if (active && save.music && t >= (this.beat || 0)) {
            let j = game.index,
              n = Math.floor(game.elapsed / (0.28 - j * 0.012)),
              freq = [110, 98, 130.81, 87.31, 146.83, 123.47][j % 6];
            this.tone(
              freq * 2 ** ([0, 7, 12, 3, 10, 7, 15, 12][(n + j) % 8] / 12),
              0.073,
              0.32,
              "triangle",
            );
            if (n % 4 === 0) this.tone(freq / 2, 0.17, 0.25);
            this.beat = t + 0.28 - j * 0.012;
          }
        }
      }
      const audio = new AudioManager(),
        keys = {},
        touch = {};
      function clearKeys() {
        for (let k in keys) keys[k] = false;
        for (let k in touch) touch[k] = false;
      }
      class PlayerController {
        input() {
          const pad = navigator.getGamepads?.()?.[0],
            axis = pad?.axes[0] || 0;
          const hit = (k, alt) =>
              +(touch[k] || keys[save.keys[k]] || keys[alt] || false),
            btn = (i) => pad?.buttons[i]?.value || 0;
          return [
            Math.max(hit("gas", "ArrowUp"), btn(7)) -
              Math.max(hit("brake", "ArrowDown"), btn(6)),
            clamp(
              hit("right", "ArrowRight") -
                hit("left", "ArrowLeft") +
                (Math.abs(axis) > 0.12 ? axis : 0),
              -1,
              1,
            ),
            hit("drift") || btn(1) > 0.5,
            hit("nitro", "ShiftRight") || btn(0) > 0.5,
          ];
        }
      }
      class AIController {
        constructor(i) {
          this.phase = rand() * 6;
          this.skill = 1 + rand() * 0.06 + (i - 3) * 0.026;
          this.lane = (i % 2 ? 1 : -1) * (1 + i * 0.55);
        }
        input(c, g) {
          let t = g.track,
            h = g.difficulty,
            curve = Math.abs(angle(t.dir(c.s + 32) - t.dir(c.s))),
            gap = g.player.s - c.s;
          let goal =
            Math.min(
              c.stats.max * 0.96,
              [36, 46, 56][h] * this.skill +
                clamp(gap * [0.024, 0.045, 0.065][h], -6, 8) -
                Math.min(24, curve * 26) +
                Math.sin(g.elapsed + this.phase),
            ) * Math.sqrt(g.weather.grip);
          let lane = this.lane + Math.sin(g.elapsed + this.phase);
          for (let b of g.cars)
            if (
              b !== c &&
              !b.done &&
              b.s > c.s &&
              b.s - c.s < 18 &&
              Math.abs(b.x - c.x) < 2.4
            )
              lane += Math.sign(c.x - b.x || 1) * (2 + h);
          lane = clamp(lane, -t.w + 1, t.w - 1);
          let look = 8 + Math.max(0, c.v) * 0.32,
            target = t.at(c.s + look, lane).sub(t.at(c.s, c.x));
          return [
            clamp((goal - c.v) / 3, -1, 1),
            clamp(
              angle(c.heading - Math.atan2(-target.x, -target.z)) *
                (3 + h * 0.35),
              -1,
              1,
            ),
            false,
            h === 2 && curve < 0.1 && gap > 15,
          ];
        }
      }
      // Store compact samples every six ticks, including height indirectly through s.
      function pose(c) {
        return [
          Math.round(c.s * 100),
          Math.round(c.x * 100),
          Math.round(angle(c.heading) * 1000),
        ];
      }
      function animate(root, a, b, f, t) {
        if (!a) return;
        b = b || a;
        let s = (a[0] + (b[0] - a[0]) * f) / 100;
        root.position.copy(t.at(s, (a[1] + (b[1] - a[1]) * f) / 100));
        root.rotation.set(
          t.pitch(s),
          a[2] / 100 + angle((b[2] - a[2]) / 1000) * f,
          0,
          "YXZ",
        );
      }
      class GhostRecorder {
        constructor(g) {
          this.g = g;
          this.key = "apex.ghost." + g.track.d.name;
          this.buffer = [];
          try {
            this.saved = JSON.parse(localStorage.getItem(this.key));
          } catch {}
          if (g.mode === 1 && this.saved?.frames?.length)
            this.model = CarFactory.make(this.saved.car, true, true);
        }
        record() {
          let g = this.g,
            c = g.player;
          if (g.mode !== 1) return;
          if (!this.buffer.length) this.buffer.push(pose(c));
          if (Math.round((g.elapsed - c.last) * 60) % 6 === 0)
            this.buffer.push(pose(c));
          if (this.model) {
            let u = (g.elapsed - c.last) * 10,
              i = Math.floor(u);
            this.model.visible = i < this.saved.frames.length;
            if (this.model.visible)
              animate(
                this.model,
                this.saved.frames[i],
                this.saved.frames[i + 1],
                u - i,
                g.track,
              );
          }
        }
        finish(lap) {
          if (this.g.mode !== 1) return;
          if (!this.saved || lap < this.saved.time) {
            this.saved = { time: lap, car: save.car, frames: this.buffer };
            try {
              localStorage.setItem(this.key, JSON.stringify(this.saved));
            } catch {
              toast("Ghost storage full");
            }
            if (!this.model) this.model = CarFactory.make(save.car, true, true);
          }
          this.buffer = [pose(this.g.player)];
        }
      }
      // Reuse the same fixed-step controller for players and computer opponents.
      class Car {
        constructor(g, id) {
          this.id = id;
          this.model = (save.car + id) % CARS.length;
          this.root = CarFactory.make(this.model, !id);
          this.stats = Shop.stats(this.model, !id);
          this.controller = id ? new AIController(id) : new PlayerController();
          this.s = g.solo
            ? 0
            : -4 - 7 * Math.floor((K.ai - id) / 2) - ((K.ai - id) % 2);
          this.x = g.solo ? 0 : id % 2 ? -3 : 3;
          this.gate = 1;
          this.laps = this.last = this.damage = this.combo = this.score = 0;
          this.best = this.finish = Infinity;
          this.fuel = 100;
          this.cool = 0;
          this.align(g);
          this.draw(g);
        }
        align(g) {
          this.v = this.slide = this.steer = 0;
          this.heading = g.track.dir(this.s);
        }
        hit(g, force) {
          if (this.cool > 0) return this.protected;
          this.protected = false;
          this.cool = 0.38;
          if (this.shield) {
            this.shield = false;
            this.protected = true;
            if (!this.id) toast("Shield absorbed impact");
            return true;
          }
          if (!this.id) audio.hit();
          if (g.damage && force > 14) {
            this.damage = Math.min(1, this.damage + force * 0.006);
            this.root.userData.scars.visible = true;
            this.root.scale.z = 1 - 0.065 * this.damage;
          }
          return false;
        }
        step(g) {
          let dt = K.step,
            t = g.track,
            c = this.stats,
            [gas, steer, hand, nitro] = this.controller.input(this, g),
            off = Math.abs(this.x) > t.w;
          this.cool -= dt;
          this.steer += (steer - this.steer) * dt * 10;
          this.boost = nitro && this.fuel > 0 && gas > 0;
          this.fuel = clamp(
            this.fuel + dt * (this.boost ? -26 : nitro ? 0 : 6),
            0,
            100,
          );
          const grip = g.weather.grip * c.grip,
            health = 1 - this.damage * 0.26;
          const previousSpeed = this.v;
          this.v +=
            dt *
            (gas *
              (gas * this.v < 0 ? c.brake * g.weather.grip : c.accel * health) +
              (this.boost ? 30 : 0) -
              Math.sin(t.pitch(this.s)) * 5);
          let cap = c.max * health * (this.boost ? K.boost : 1);

          this.v = clamp(
            this.v *
              (1 -
                dt *
                  (0.047 +
                    K.drag * Math.abs(this.v) +
                    (off ? 1.1 : 0) +
                    (hand ? 0.57 : 0))),
            -K.reverse,
            Math.max(cap, previousSpeed - 30 * dt),
          );
          this.heading -=
            ((this.steer *
              K.turn *
              clamp(this.v / 9, -1, 1) *
              (hand ? 1.45 : 1) *
              (0.65 + grip * 0.037)) /
              (1 + Math.abs(this.v) / 75)) *
            dt;
          this.slide +=
            (-this.steer * this.v * (hand ? 0.66 : (0.075 * 10) / grip) -
              this.slide) *
            dt *
            (hand ? 3 : grip);
          let a = angle(t.dir(this.s) - this.heading),
            old = this.s;
          this.s += (Math.cos(a) * this.v - Math.sin(a) * this.slide) * dt;
          this.x += (Math.sin(a) * this.v + Math.cos(a) * this.slide) * dt;
          if (Math.abs(this.x) > t.limit) {
            let d = Math.sign(this.x);
            this.x = d * (t.limit - 0.09);
            this.heading = t.dir(this.s) + d * 0.24 * Math.sign(this.v);
            if (!this.hit(g, Math.abs(this.v))) this.v *= 0.6;
            this.slide = -d * 4;
          }
          this.root.userData.brake.visible = gas < 0;
          if (!this.id) {
            this.drifting =
              Math.abs(this.v) > 7 &&
              ((hand && Math.abs(this.steer) > 0.18) ||
                Math.abs(this.slide) > 5);
            this.combo = this.drifting ? this.combo + dt : 0;
            if (this.combo >= 10) awards.award(1);
            if (this.drifting)
              this.score +=
                dt *
                (40 + Math.abs(this.slide) * 6) *
                Math.min(4, 1 + this.combo / 3);
            if (this.boost) g.puff(2);
            else if ((off || this.drifting) && Math.abs(this.v) > 6)
              g.puff(off ? 1 : 0);
            g.ghost.record();
          }
          let next = (this.gate * t.L) / K.gates;
          if (old < next && this.s >= next) {
            if (this.gate % K.gates === 0) {
              let lap = g.elapsed - this.last;
              this.best = Math.min(this.best, lap);
              if (!this.id) {
                g.ghost.finish(lap);
                let key = t.d.name;
                if (!save.best[key] || lap < save.best[key]) {
                  save.best[key] = lap;
                  awards.award(4);
                  store.save();
                }
              }
              this.last = g.elapsed;
              if (++this.laps === g.laps) {
                this.done = true;
                this.finish = g.elapsed;
                this.root.visible = !this.id;
              }
            }
            this.gate++;
          }
        }
        draw(g) {
          let o = this.root,
            t = g.track;
          o.position.copy(t.at(this.s, this.x));
          o.rotation.set(
            t.pitch(this.s) * Math.cos(t.dir(this.s) - this.heading),
            this.heading,
            0,
            "YXZ",
          );
          for (let w of o.userData.wheels) {
            w.wheel.rotation.x -= (this.v * K.step) / 0.4;
            if (w.z < 0) w.pivot.rotation.y = -this.steer * 0.48;
          }
        }
      }

      // Menus and showroom
      function button(name, action, cls = "", disabled = false) {
        return `<button class="${cls}" onclick="${action}" ${disabled ? "disabled" : ""}>${name}</button>`;
      }
      function select(label, options, value, action) {
        return `<label>${label}<select onchange="${action}">${options.map((s, i) => `<option value="${i}" ${i === value ? "selected" : ""}>${s}</option>`).join("")}</select></label>`;
      }
      class Garage {
        show(home = false) {
          game.state = home ? "home" : "garage";
          resetScene();
          let i = home ? save.car : this.i,
            c = CARS[i],
            m = Shop.mods(i),
            stats = Shop.stats(i);
          this.root = CarFactory.make(i, true);
          this.root.rotation.y = home ? -0.88 : -0.64;
          this.root.rotation.y += Math.PI;
          scene.background = new T.Color("#1e303c");
          scene.fog = new T.Fog("#1e303c", 12, 42);
          skyLight.intensity = 1.24;
          sun.position.set(-5, 9, 4);
          sun.intensity = 1.28;
          let pad = put(
            scene,
            new T.CylinderGeometry(3.75, 3.88, 0.26, 72),
            "#41505a",
            0,
            -0.14,
            0,
          );
          pad.receiveShadow = true;
          let ring = put(
            scene,
            new T.TorusGeometry(3.59, 0.022, 6, 96),
            "#ff682a",
            0,
            0.005,
            0,
            true,
          );
          ring.rotation.x = Math.PI / 2;
          let floor = put(
            scene,
            new T.PlaneGeometry(300, 300),
            "#172630",
            0,
            -0.29,
            0,
          );
          floor.rotation.x = -Math.PI / 2;
          floor.receiveShadow = true;
          let grid = new T.GridHelper(90, 45, 0x456779, 0x385260);
          grid.position.y = -0.27;
          scene.add(grid);
          for (let j = -10; j < 11; j++)
            box(
              scene,
              j % 4 ? "#364d59" : "#f9733a",
              j * 1.3,
              3,
              -10,
              0.17,
              14,
              0.14,
              true,
            ).rotation.z = -0.38;
          this.view();
          if (home) return;
          let owned = save.owned[i];
          menu.page(
            `<article class="compact"><div class="row">${button("‹", "garage.move(-1)")}<small>Garage　${i + 1} / ${CARS.length}</small>${button("›", "garage.move(1)")}</div>
 <h2 style="font-size:32px;margin:14px 0">${c.name}</h2>
 ${[
   ["Top speed", stats.max, 105],
   ["Acceleration", stats.accel, 48],
   ["Handling", stats.grip, 18],
   ["Braking", stats.brake, 58],
 ]
   .map(
     ([n, v, h]) =>
       `<div class="line">${n}<progress value="${v}" max="${h}"></progress></div>`,
   )
   .join("")}
 <div class="row" style="margin:14px 0">${paints.map((p, j) => `<button aria-label="Paint ${j + 1}" style="background:${p}" class="paint ${m.color === j ? "chosen" : ""}" onclick="garage.change('color',${j})"></button>`).join("")}</div>
 <div class="row">${["Alloy", "Gold", "Aero"].map((n, j) => button(n, `garage.change('wheel',${j})`, m.wheel === j ? "chosen" : "")).join("")}</div>
 ${
   owned
     ? Object.keys(UPGRADES)
         .map(
           (k) =>
             `<div class="line">${k.toUpperCase()}　${m[k]} / 3 ${button(m[k] === 3 ? "MAX" : "＋ " + UPGRADES[k][m[k]] + " ◈", `Shop.buy(${i},'${k}')`, "", m[k] === 3 || save.coins < UPGRADES[k][m[k]])}</div>`,
         )
         .join("")
     : `<p>Locked · ${c.price} coins</p>`
 }
 <footer>${button("Back", "menu.tracks()")}${owned ? button("Race settings →", "garage.choose()", "go") : button("Unlock " + c.price + " ◈", `Shop.buy(${i})`, "go", save.coins < c.price)}</footer></article>`,
            "hero",
          );
        }
        view() {
          let compact = innerWidth <= 750 && innerHeight > 500;
          // Fit the full rotating silhouette even on narrow phones.
          const aspect = innerWidth / innerHeight;
          const distance = Math.max(7, (compact ? 6.4 : 12.8) / aspect);
          camera.position.set(0, 0.61 + distance * 0.26, distance);
          camera.fov = compact ? 48 : 39;
          camera.lookAt(0, 0.61, 0);
          camera.setViewOffset(
            innerWidth,
            innerHeight,
            compact ? 0 : -innerWidth * 0.208,
            compact ? innerHeight * 0.246 : 0,
            innerWidth,
            innerHeight,
          );
        }
        move(d) {
          this.i = wrap(this.i + d, CARS.length);
          this.show();
        }
        change(k, v) {
          Shop.mods(this.i)[k] = v;
          store.save();
          let a = this.root.rotation.y;
          this.show();
          this.root.rotation.y = a;
        }
        choose() {
          save.car = this.i;
          store.save();
          menu.setup();
        }
      }
      class MenuManager {
        page(html, cls = "") {
          let el = $("menu");
          el.className = cls;
          el.hidden = false;
          el.innerHTML =
            `<header><span class="logo">APEX<i> //</i> <small>WORLD TOUR</small></span><span>◈ ${save.coins}　${button("Home", "menu.home()")}</span></header>` +
            html;
          el.scrollTop = 0;
          for (let k of ["photo", "hud", "replay"]) $(k).hidden = true;
          clearKeys();
        }
        home() {
          this.binding = null;
          game.clear();
          garage.show(true);
          this.page(
            `<div class="home"><small>Series 01　 /　 World tour</small><h1>APEX<b>.</b></h1><p>${TRACKS.length} circuits　 /　 ${CARS.length} machines　 /　 One trophy</p>
 ${button("Start driving　 →", "menu.modes()", "go")}<footer>${button("Settings", "menu.settings()")}${button("Achievements", "menu.awards()")}</footer></div>`,
            "hero",
          );
        }
        modes() {
          game.state = "menu";
          this.page(
            `<h2>Choose your event</h2><div class="grid">${modes.map((name, i) => `<button class="card" onclick="menu.mode(${i})"><small>0${i + 1}　 ↗</small><h3>${name}</h3><p>${["Race five rivals for coins.", "Chase your fastest solo lap. No pickups.", "Race every circuit. Earn 10 / 8 / 6 / 4 / 2 / 1 points.", "Chain slides for points. Finish to bank your score."][i]}</p></button>`).join("")}</div>`,
          );
        }
        mode(i) {
          game.mode = i;
          game.round = 0;
          game.points = Array(K.ai + 1).fill(0);
          this.tracks();
        }
        tracks() {
          game.state = "menu";
          this.page(
            `<small>${modes[game.mode]}</small><h2>${game.mode === 2 ? "Choose opening circuit" : "Select circuit"}</h2><div class="grid">${TRACKS.map((t, i) => `<button class="card" onclick="menu.track(${i})"><small style="color:${t.map}">0${i + 1} / ${t.difficulty} · ${t.weather}</small><canvas width="320" height="210" id="t${i}"></canvas><h3>${t.name}</h3>${t.laps} laps　 ·　 Best ${time(save.best[t.name])}</button>`).join("")}</div><footer>${button("Back", "menu.modes()")}</footer>`,
          );
          TRACKS.forEach((d, i) => new TrackBuilder(d, true).map($("t" + i)));
        }
        track(i) {
          game.index = i;
          game.weatherOverride = false;
          game.laps = TRACKS[i].laps;
          game.kind = TRACKS[i].weather;
          garage.i = save.car;
          garage.show();
        }
        setup() {
          game.state = "menu";
          let d = TRACKS[game.index];
          this
            .page(`<article><small>${modes[game.mode]}　 /　 ${CARS[save.car].name}</small><h2 style="font-size:37px">${d.name}</h2>
 ${select("Difficulty", levels, game.difficulty, "game.difficulty=+this.value")}
 ${select("Weather", weather, weather.indexOf(game.kind), "game.kind=weather[this.value];game.weatherOverride=true")}
 ${select(
   "Laps",
   Array.from({ length: 10 }, (_, j) => j + 1),
   game.laps - 1,
   "game.laps=+this.value+1",
 )}
 <label>Day / night cycle<input type="checkbox" ${game.cycle ? "checked" : ""} onchange="game.cycle=this.checked"></label>
 <label>Impact damage<input type="checkbox" ${game.damage ? "checked" : ""} onchange="game.damage=this.checked"></label>
 <p>Arrow keys or WASD · Space drift · Shift boost<br>C camera · P pause · R reset · B mirror · F photo · M mute<br>Controller · left stick, RT, LT, A boost, B drift</p>
 <p>Blue + boost　 /　 Gold + coins　 /　 Green + shield</p>
 <footer>${button("Garage", "garage.show()")}${button("Start race →", "game.start()", "go")}</footer></article>`);
        }
        settings() {
          game.state = "menu";
          this
            .page(`<article><h2>Settings</h2><label>Master volume<input type="range" min="0" max="1" step=".01" value="${save.volume}" oninput="save.volume=+this.value;store.save()"></label>
 <label>Synth soundtrack<input type="checkbox" ${save.music ? "checked" : ""} onchange="save.music=this.checked;store.save()"></label>
 ${select("Graphics", ["Low", "Medium", "High"], save.quality, "save.quality=+this.value;store.save()")}
 <p>Choose an action, then press a key. Arrow keys remain available.</p><div class="grid compact">${Object.keys(
   save.keys,
 )
   .map((k) =>
     button(
       k + " · " + save.keys[k].replace("Key", ""),
       `menu.binding='${k}';this.textContent='Press key…'`,
     ),
   )
   .join("")}</div>
 <footer>${button("Reset keys", "save.keys={...K.keys};menu.binding=null;store.save();menu.settings()")}${button("Done", "menu.home()", "go")}</footer></article>`);
        }
        awards() {
          game.state = "menu";
          this.page(
            `<article><h2>Achievements</h2>${awards.names.map((s, i) => `<p>${save.awards.includes(i) ? "⭐" : "○"}　${s}</p>`).join("")}<p>Best drift score　${save.drift || 0}</p>${button("Back", "menu.home()")}</article>`,
          );
        }
        pause() {
          this.page(
            `<article><h2>Paused</h2><footer>${button("Resume", "game.pause()", "go")}${button("Restart", "game.start()")}${button("Quit to menu", "menu.home()")}</footer></article>`,
            "overlay",
          );
        }
        table(final = false) {
          let g = game,
            rows = final
              ? [...g.cars].sort(
                  (a, b) => g.points[b.id] - g.points[a.id] || a.id - b.id,
                )
              : g.order();
          return rows
            .map(
              (c, i) =>
                `<div class="line"><span>${i + 1}　${c.id ? "Rival " + c.id : "<b>YOU</b>"} · ${CARS[c.model].name}</span>${final ? "" : isFinite(c.finish) ? time(c.finish) : "DNF"} ${g.mode === 2 ? g.points[c.id] + " pts" : ""}</div>`,
            )
            .join("");
        }
        results() {
          let g = game;
          g.state = "results";
          this.page(
            `<article><small>${TRACKS[g.index].name}　 ${g.mode === 2 ? "Round " + (g.round + 1) + " / " + TRACKS.length : ""}</small><h2>${g.mode === 3 ? Math.floor(g.player.score) + " pts" : g.solo ? "Trial complete" : "Race results"}</h2>
 ${this.table()}<p>Best lap　${time(g.player.best)}　 ·　 Total　${time(g.player.finish)}</p><h3>+ ${g.earned} ◈　 /　 Balance ${save.coins}</h3>
 <p>${g.unlocks.length ? "Ready to unlock in Garage · " + g.unlocks.join(", ") : "Spend coins in Garage on cars and upgrades."}</p>
 <footer>${button("Replay", "game.replay()")}${g.mode === 2 ? button(g.round + 1 === TRACKS.length ? "Trophy →" : "Next race →", "menu.next()", "go") : button("Race again", "game.start()", "go")}${button("Menu", "menu.home()")}</footer></article>`,
            "overlay",
          );
        }
        next() {
          if (++game.round === TRACKS.length) {
            awards.award(3);
            this.page(
              `<article><small>World tour · final standings</small><h2>🏆 ${game.points[0] === Math.max(...game.points) ? "Champion" : "Tour complete"}</h2>${this.table(true)}${button("Main menu", "menu.home()", "go")}</article>`,
            );
            return;
          }
          game.index = (game.index + 1) % TRACKS.length;
          game.kind = game.tourWeather || TRACKS[game.index].weather;
          game.start();
        }
      }

      // Cameras, race lifecycle, particles and replay.
      class Camera {
        constructor() {
          this.mode = 0;
          this.rear = new T.PerspectiveCamera(57, 3.84, 0.1, 1100);
          this.az = 1;
          this.el = 0.32;
          this.radius = 6;
        }
        update(g, dt) {
          let o = g.player.root,
            p = o.position,
            f = V(0, 0, -1).applyQuaternion(o.quaternion),
            m = g.state === "replay" ? 0 : this.mode;
          camera.up.set(0, 1, 0);
          if (g.state === "photo" || (g.state === "replay" && g.orbit)) {
            let photo = g.state === "photo",
              a = photo ? this.az : g.cursor * 0.58,
              r = photo ? this.radius : 9,
              el = photo ? this.el : 0.38;
            camera.position
              .copy(p)
              .add(
                V(
                  Math.sin(a) * r * Math.cos(el),
                  0.7 + r * Math.sin(el),
                  Math.cos(a) * r * Math.cos(el),
                ),
              );
            camera.lookAt(p.clone().add(V(0, 0.7, 0)));
            camera.fov = 53;
          } else {
            let dest = p.clone().addScaledVector(f, [-9.8, 1.26, 0][m]);
            dest.y += [4.65, 1.47, 48][m];
            camera.position.lerp(dest, m ? 1 : 1 - Math.exp(-13 * dt));
            if (m === 2) {
              camera.up.set(0, 0, -1);
              // Follow the lower lane underneath the overpass.
              if (g.track.d.scenery === "bridge" && p.y < 2) {
                const dist = Math.abs(p.z + 0.84 * p.x) / 1.306;
                if (dist < 42)
                  camera.position.y =
                    p.y + 10 + 38 * clamp((dist - 12) / 30, 0, 1);
              }
            }
            camera.lookAt(
              p
                .clone()
                .addScaledVector(f, m === 2 ? 0 : 7)
                .add(V(0, m === 1 ? 1.19 : 0, 0)),
            );
            let goal =
              62 + Math.abs(g.player.v) * 0.19 + (g.player.boost ? 10 : 0);
            camera.fov += (goal - camera.fov) * Math.min(1, dt * 9);
          }
          camera.updateProjectionMatrix();
          this.rear.position.copy(p).addScaledVector(f, -2.25);
          this.rear.position.y += 1.52;
          this.rear.lookAt(
            p
              .clone()
              .addScaledVector(f, -24)
              .add(V(0, 1, 0)),
          );
        }
        mirror() {
          // Copy a small secondary viewport before drawing the main scene.
          const c = $("mirror"),
            w = Math.min(384, innerWidth),
            h = w / 3.84;
          renderer.setViewport(0, 0, w, h);
          renderer.setScissor(0, 0, w, h);
          renderer.setScissorTest(true);
          renderer.render(scene, this.rear);
          const ctx = c.getContext("2d"),
            r = renderer.getPixelRatio();
          ctx.setTransform(-1, 0, 0, 1, c.width, 0);
          ctx.drawImage(
            $("view"),
            0,
            $("view").height - h * r,
            w * r,
            h * r,
            0,
            0,
            c.width,
            c.height,
          );
          renderer.setScissorTest(false);
          renderer.setViewport(0, 0, innerWidth, innerHeight);
        }
      }
      class HUD {
        draw(g) {
          let p = g.player,
            n = g.order().indexOf(p) + 1;
          $("stats").innerHTML =
            `<b>${g.solo ? modes[g.mode] : n + (["", "st", "nd", "rd"][n] || "th") + " / " + g.cars.length}</b>　 LAP ${Math.min(g.laps, p.laps + 1)}/${g.laps}<br>TIME　${time(g.elapsed)}<br>LAP　 ${time(g.elapsed - p.last)}<br>BEST　${time(p.best)}<br>◈ ${g.loot} ${p.shield ? " 🛡" : ""} ${g.damage ? " · DMG " + Math.round(p.damage * 100) + "%" : ""} ${audio.muted ? "🔇" : ""}${g.mode === 3 ? "<br>" + Math.floor(p.score) + " pts · " + p.combo.toFixed(1) + "s" : ""}`;
          $("gauge").innerHTML =
            `<strong>${Math.round(Math.abs(p.v) * 3.6)}</strong> ${p.v < 0 ? "R " : ""} km/h<br>NITRO　${Math.floor(p.fuel)}%<br><progress max="100" value="${p.fuel}"></progress>`;
          $("rush").hidden = !p.boost;
          $("center").textContent =
            g.state === "count"
              ? Math.ceil(g.left)
              : g.elapsed < 1
                ? "GO!"
                : "";
          $("mirror").hidden = !g.mirror;
          g.track.map($("map"), g.cars);
        }
      }
      class Game {
        constructor() {
          this.difficulty = 1;
          this.hud = new HUD();
          this.cam = new Camera();
          this.clear();
        }
        clear() {
          this.cars = [];
          this.frames = [];
          this.particles = [];
          this.pickups = [];
          this.track = this.ghost = this.player = this.weather = null;
          garage && (garage.root = null);
          this.state = "menu";
          clearKeys();
        }
        start() {
          if (this.mode === 2 && !this.round)
            this.tourWeather = this.weatherOverride ? this.kind : null;
          this.clear();
          resetScene();
          audio.start();
          this.track = new TrackBuilder(TRACKS[this.index]);
          this.solo = this.mode === 1 || this.mode === 3;
          this.cars = Array.from(
            { length: this.solo ? 1 : K.ai + 1 },
            (_, i) => new Car(this, i),
          );
          this.player = this.cars[0];
          this.weather = new WeatherSystem(
            this.track,
            this.kind === "Random"
              ? weather[Math.floor(rand() * 4)]
              : this.kind,
            this.cycle,
            this.player.root,
          );
          this.ghost = new GhostRecorder(this);
          this.cam.mode = 0;
          this.elapsed = this.tickNo = this.loot = this.particle = 0;
          this.left = 3;
          this.state = "count";
          this.frames.push(this.cars.map(pose));
          if (this.mode === 1) this.ghost.buffer.push(pose(this.player));
          this.cam.update(this, 1);
          for (let i = 0; i < K.quality[save.quality][2]; i++) {
            let o = put(
              scene,
              geo("cloud", () => new T.IcosahedronGeometry(0.36)),
              new T.MeshBasicMaterial({ transparent: true, depthWrite: false }),
            );
            o.visible = false;
            this.particles.push(o);
          }
          if (this.mode !== 1)
            for (let i = 1; i <= 15; i++) {
              let s = (this.track.L * i) / 16,
                x = [0, -2, 2, 0, 1][i % 5],
                type = i % 3,
                col = ["#36dfff", "#ffd342", "#4dff97"][type],
                o = new T.Group();
              scene.add(o);
              o.position.copy(this.track.at(s, x));
              o.position.y += 1.36;
              let shape =
                type === 1
                  ? geo("coin", () =>
                      new T.CylinderGeometry(0.69, 0.69, 0.18, 16).rotateX(
                        Math.PI / 2,
                      ),
                    )
                  : geo("gem", () => new T.OctahedronGeometry(0.72));
              put(o, shape, col, 0, 0, 0, true);
              put(
                o,
                geo("halo", () => new T.TorusGeometry(0.91, 0.055, 6, 22)),
                col,
                0,
                0,
                0,
                true,
              );
              let halo = put(
                o,
                geo("bubble", () => new T.SphereGeometry(1.1, 10, 8)),
                new T.MeshBasicMaterial({
                  color: col,
                  transparent: true,
                  opacity: 0.16,
                  depthWrite: false,
                }),
              );
              this.pickups.push({ s, x, type, o, lap: -1 });
            }
          $("menu").hidden = true;
          $("replay").hidden = true;
          $("hud").hidden = false;
          this.hud.draw(this);
          audio.tone(500, 0.3, 0.27);
        }
        pause() {
          if (this.state === "pause") {
            this.state = this.before;
            $("menu").hidden = true;
            $("hud").hidden = false;
            clearKeys();
          } else if (["race", "count"].includes(this.state)) {
            this.before = this.state;
            this.state = "pause";
            menu.pause();
          }
        }
        photo() {
          if (!["photo", "race"].includes(this.state)) return;
          let on = this.state === "race";
          this.state = on ? "photo" : "race";
          clearKeys();
          $("photo").hidden = !on;
          $("hud").hidden = on;
          if (!on) this.cam.update(this, 1);
        }
        snap() {
          renderer.render(scene, camera);
          let a = document.createElement("a");
          a.download = "APEX-" + Date.now() + ".png";
          a.href = $("view").toDataURL("image/png");
          a.click();
        }
        order() {
          return [...this.cars].sort(
            (a, b) => a.finish - b.finish || b.s - a.s,
          );
        }
        puff(k) {
          let p = this.player,
            o = this.particles[this.particle++ % this.particles.length];
          o.visible = true;
          o.position.copy(
            this.track.at(p.s - 2.27, p.x + (rand() > 0.5 ? 0.63 : -0.63)),
          );
          o.position.y += 0.42;
          o.material.color.setHex(
            [0xffffff, 0xe9b178, rand() > 0.5 ? 0xff7020 : 0x39deff][k],
          );
          o.material.opacity = k === 2 ? 1 : 0.58;
          o.scale.setScalar(0.56);
          o.flame = k === 2;
        }
        collide() {
          let L = this.track.L;
          for (let a of this.cars)
            for (let b of this.cars) {
              if (a.id >= b.id || a.done || b.done) continue;
              let ds = wrap(a.s - b.s + L / 2, L) - L / 2,
                dx = a.x - b.x;
              if (Math.abs(ds) > 4.2 || Math.abs(dx) > 2.18) continue;
              let r = ds > 0 ? b : a,
                f = r === a ? b : a,
                dv = Math.max(0, r.v - f.v),
                total = a.stats.mass + b.stats.mass;
              let push = (Math.sign(dx) || 1) * (2.19 - Math.abs(dx));
              a.x += (push * b.stats.mass) / total;
              b.x -= (push * a.stats.mass) / total;
              if (!r.hit(this, dv)) r.v -= (1.16 * dv * f.stats.mass) / total;
              if (!f.hit(this, dv)) f.v += (1.16 * dv * r.stats.mass) / total;
            }
        }
        tick() {
          if (this.state === "count") {
            let last = Math.ceil(this.left);
            this.left = Math.max(0, this.left - K.step);
            if (this.left < 1e-7) this.left = 0;
            if (last !== Math.ceil(this.left))
              audio.tone(this.left ? 500 : 1000, 0.28, 0.25);
            if (!this.left) this.state = "race";
            return;
          }
          if (this.state !== "race") return;
          this.elapsed = ++this.tickNo * K.step;
          let p = this.player,
            L = this.track.L;
          for (let c of this.cars) if (!c.done) c.step(this);
          this.collide();
          for (let c of this.cars) c.draw(this);
          for (let a of this.pickups) {
            a.o.visible = a.lap !== p.laps;
            a.o.rotation.y += 0.047;
            if (
              a.o.visible &&
              Math.abs(p.s - (a.s + p.laps * L)) < 1.8 &&
              Math.abs(p.x - a.x) < 1.9
            ) {
              a.lap = p.laps;
              a.o.visible = false;
              if (a.type === 0) p.fuel = 100;
              else if (a.type === 1) this.loot += 10;
              else p.shield = true;
              audio.tone(680 + a.type * 160, 0.22, 0.18);
            }
          }
          for (let o of this.particles)
            if (o.visible) {
              o.position.y += 0.017;
              o.scale.addScalar(0.031);
              o.material.opacity -= o.flame ? 0.14 : 0.019;
              if (o.material.opacity <= 0) o.visible = false;
            }
          if (this.tickNo % 6 === 0 || p.done)
            this.frames.push(this.cars.map(pose));
          if (p.done) this.finish();
        }
        finish() {
          let total = this.elapsed;
          for (
            let i = 0;
            i < 7200 * this.laps && this.cars.some((c) => !c.done);
            i++
          ) {
            this.elapsed += K.step;
            for (let c of this.cars) if (!c.done) c.step(this);
          }
          this.elapsed = total;
          let rows = this.order(),
            rank = rows.indexOf(this.player);
          if (this.mode === 2)
            rows.forEach((c, i) => (this.points[c.id] += K.points[i] || 0));
          if (!this.solo && rank === 0 && this.difficulty === 2)
            awards.award(0);
          if (this.mode === 3)
            save.drift = Math.max(
              save.drift || 0,
              Math.floor(this.player.score),
            );
          this.earned =
            this.loot +
            (this.solo ? 65 : 145 - rank * 16) +
            Math.min(220, Math.floor(this.player.score / 100));
          save.coins += this.earned;
          this.unlocks = CARS.filter(
            (c, i) => !save.owned[i] && c.price <= save.coins,
          ).map((c) => c.name);
          store.save();
          menu.results();
        }
        replay() {
          this.state = "replay";
          this.cursor = 0;
          this.orbit = false;
          $("menu").hidden = true;
          $("replay").hidden = false;
          for (let o of this.particles) o.visible = false;
          for (let a of this.pickups) a.o.visible = false;
          if (this.ghost.model) this.ghost.model.visible = false;
          this.play(0);
          this.cam.update(this, 1);
        }
        play(dt) {
          this.cursor += dt;
          let u = this.cursor * 10,
            i = Math.floor(u);
          if (i >= this.frames.length - 1) {
            menu.results();
            return;
          }
          this.cars.forEach((c, j) => {
            c.root.visible = this.cursor <= c.finish;
            animate(
              c.root,
              this.frames[i][j],
              this.frames[i + 1][j],
              u - i,
              this.track,
            );
          });
        }
        render(dt) {
          if (["home", "garage"].includes(this.state)) {
            garage.root.rotation.y +=
              dt * (this.state === "home" ? 0.11 : 0.44);
          } else if (
            ["count", "race", "photo", "replay"].includes(this.state)
          ) {
            if (this.state === "replay") this.play(dt);
            this.cam.update(this, dt);
            this.weather.update(
              this.state === "replay" ? this.cursor : this.elapsed,
              this.player.root.position,
              this.state === "photo" ? 0 : dt,
            );
            if (["count", "race"].includes(this.state)) {
              if (this.mirror) this.cam.mirror();
              if (!this.nextHUD || performance.now() > this.nextHUD) {
                this.hud.draw(this);
                this.nextHUD = performance.now() + 45;
              }
            }
          } else return;
          renderer.render(scene, camera);
        }
      }
      // Input and application entry point.
      function boot() {
        renderer = new T.WebGLRenderer({ canvas: $("view"), antialias: true });
        game = new Game();
        garage = new Garage();
        menu = new MenuManager();
        menu.home();
        window.onresize = () => {
          renderer.setSize(innerWidth, innerHeight, false);
          camera.aspect = innerWidth / innerHeight;
          if (["garage", "home"].includes(game.state)) garage.view();
          camera.updateProjectionMatrix();
        };
        for (let b of document.querySelectorAll("[data-key]")) {
          b.onpointerdown = (e) => {
            b.setPointerCapture(e.pointerId);
            touch[b.dataset.key] = true;
          };
          b.onpointerup =
            b.onlostpointercapture =
            b.onpointercancel =
              () => (touch[b.dataset.key] = false);
        }
        window.onkeydown = (e) => {
          let k = e.code;
          if (menu.binding) {
            e.preventDefault();
            let j = menu.binding;
            menu.binding = null;
            if (k === "Escape") {
              menu.settings();
              return;
            }
            if (k.startsWith("Arrow") || k === "ShiftRight") {
              toast("Reserved alternate key");
              menu.settings();
              return;
            }
            for (let a in save.keys)
              if (save.keys[a] === k) save.keys[a] = save.keys[j];
            save.keys[j] = k;
            store.save();
            menu.settings();
            return;
          }
          if (game.state === "garage" && k.startsWith("Arrow")) {
            if (k === "ArrowLeft" || k === "ArrowRight")
              garage.move(k === "ArrowLeft" ? -1 : 1);
            return;
          }
          if (!["race", "pause", "count", "photo"].includes(game.state)) return;
          if (k.startsWith("Arrow") || Object.values(save.keys).includes(k))
            e.preventDefault();
          keys[k] = true;
          if (e.repeat) return;
          let action = Object.keys(save.keys).find((a) => save.keys[a] === k);
          if (action === "pause" || k === "Escape") {
            if (game.state === "photo") game.photo();
            else game.pause();
          }
          if (action === "photo") game.photo();
          if (action === "mute") audio.muted = !audio.muted;
          if (action === "camera") game.cam.mode = (game.cam.mode + 1) % 3;
          if (action === "mirror") game.mirror = !game.mirror;
          if (action === "reset" && game.state === "race") {
            game.player.x = 0;
            game.player.align(game);
          }
        };
        window.onkeyup = (e) => (keys[e.code] = false);
        window.onblur = () => {
          clearKeys();
          if (["count", "race"].includes(game.state)) game.pause();
        };
        let drag = null;
        let view = $("view");
        view.onpointerdown = (e) => {
          if (game.state === "photo") {
            view.setPointerCapture(e.pointerId);
            drag = [e.clientX, e.clientY];
          }
        };
        view.onpointermove = (e) => {
          if (!drag) return;
          game.cam.az -= (e.clientX - drag[0]) * 0.011;
          game.cam.el = clamp(
            game.cam.el + (e.clientY - drag[1]) * 0.009,
            0.04,
            1.53,
          );
          drag = [e.clientX, e.clientY];
        };
        view.onlostpointercapture = () => (drag = null);
        view.onwheel = (e) => {
          if (game.state === "photo")
            game.cam.radius = clamp(game.cam.radius + e.deltaY * 0.01, 3, 33);
        };
        let last = performance.now(),
          bank = 0;
        function loop(now) {
          let dt = clamp((now - last) / 1000, 0, 0.1);
          last = now;
          bank += dt;
          while (bank >= K.step) {
            game.tick();
            bank -= K.step;
          }
          audio.update();
          game.render(dt);
          requestAnimationFrame(loop);
        }
        requestAnimationFrame(loop);
      }
      if (T)
        try {
          boot();
        } catch (e) {
          $("menu").textContent = "Unable to start WebGL · " + e.message;
          throw e;
        }
    </script>
  </body>
</html>
```
