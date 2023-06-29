### Code
We werken met promises omdat MongoDB geen callbacks accepteert.
Voor onze API hebben we gebruik gemaakt van de OpenMeteo API. Door een server-side fetch geschreven te hebben kunnen we de data gebruiken die we terugkrijgen:

#### WeatherApi.js
```js
export const getWeatherData = async (latitude, longitude, daily, timezone) => {
  const url = `https://api.open-meteo.com/v1/forecast?latitude=${latitude}&longitude=${longitude}&daily=${daily}&timezone=${encodeURIComponent(
    timezone
  )}`;

  try {
    const response = await fetch(url);
    const data = await response.json();

    if (!response.ok) {
      throw new Error(
        data.message || "Unknown error occurred while fetching weather data"
      );
    }

    return data;
  } catch (error) {
    console.error(`Error: ${error}`);
    throw error;
  }
};
```

Deze functie fetched de weergegevens, het neemt de latitude, longitude, daily en timezone als parameters en creëert een URL om een GET request te maken naar de API. We krijgen een JSON terug.

#### db.js
```js
import mongoose from 'mongoose';
import dotenv from 'dotenv';
dotenv.config();

// Connectie MongoDB
import mongoose from "mongoose";
import dotenv from "dotenv";
dotenv.config();

// Connectie MongoDB
mongoose.connect(process.env.MONGO_URI, {
  useNewUrlParser: true,
  useUnifiedTopology: true,
});

const db = mongoose.connection;
db.on("error", console.error.bind(console, "connection error:"));
db.once("open", function () {
  console.log("Connected to the database!");
});

// schema
const UserInfoSchema = new mongoose.Schema({
  rainAmount: Number,
  totalRainCollected: Number,
  waterDrains: Number,
  rainBarrels: Number,
  roofSurface: Number,
  rainBarrelEmptied: Boolean,
  nextRainDay: String,
  fullRainBarrelDay: String,
  nextRainAmount: Number,
});

// Model Definiëren
const UserInfo = mongoose.model("UserInfo", UserInfoSchema);

export { UserInfo };
```
Hier leggen we de MongoDB connectie doormiddel van Mongoose en definiëren we een UserInfo collection. De MONGO_URI halen we uit ons .env bestand voor de veiligheid van onze connectie.

#### UpdateWeatherData
```js
async function updateWeatherData() {
  try {
    const userInfo = await UserInfo.findOne().sort("-_id").exec();
    const data = await getWeatherData(
      52.37,
      4.89,
      "precipitation_sum",
      "Europe/Berlin"
    );
    await collectAndStoreRainData(data, userInfo);
    await calculateAndStoreStatistics(data, userInfo);
  } catch (error) {
    console.error(`Error: ${error}`);
  }
}
```
Deze functie haalt de meest recente gebruikersinformatie op uit de database. Vervolgens de actuele weergegevens. Met deze informatie wordt vervolgens gebruikt om te berekenen hoeveel regen er op het dakoppervlak vaslt en om de statistieken te genereren. Dit wordt dan getriggered door een cron-job.

#### CollectAndStoreRainData.js
```js
export const collectAndStoreRainData = async (data, userInfo) => {
  const currentDayPrecipitation = data.daily.precipitation_sum[0];
  let totalRain = userInfo.rainAmount || 0;

  totalRain += currentDayPrecipitation * userInfo.roofSurface;
  userInfo.totalRainCollected = userInfo.totalRainCollected
    ? userInfo.totalRainCollected +
      currentDayPrecipitation * userInfo.roofSurface
    : currentDayPrecipitation * userInfo.roofSurface; // new line

  userInfo.rainAmount = parseFloat(
    (totalRain > 400 ? 400 : totalRain).toFixed(1)
  );

  // Save updated userInfo
  await userInfo.save();
};
```

Bij deze functie nemen we de user informatie als argumenten en berekenen we de totale hoeveelheid regen die verzameld is. Dit doen we door het te vermenigvuldigen met het oppervlakte van het dak. vervolgens slaan we deze informatie op in de userInfo collection.

#### CalculateAndStoreStatistics.js
```js
export const calculateAndStoreStatistics = async (data, userInfo) => {
  let fullRainBarrelDay = "";
  let nextRainDay = "";
  let nextRainAmount = 0;

  // Tijdelijke variabele voor regenhoeveelheden
  let projectedRainAmount = userInfo.rainAmount;

  for (let index = 0; index < data.daily.precipitation_sum.length; index++) {
    const precipitation = data.daily.precipitation_sum[index];

    const rainInLitres = userInfo.roofSurface * precipitation;

    // Toevoegen aan projected hoeveelheid
    projectedRainAmount += rainInLitres;

    // Als het de eerste rainy day is noteer
    if (precipitation > 0 && nextRainDay === "") {
      nextRainDay = data.daily.time[index];
      nextRainAmount = precipitation;
    }

    // Als de ton vol is en het is de eerste keer
    if (projectedRainAmount >= 400 && fullRainBarrelDay === "") {
      fullRainBarrelDay = data.daily.time[index];
      // Stopt het toevoegen als het niet meer nodig is.
      break;
    }
  }

  userInfo.fullRainBarrelDay = fullRainBarrelDay
    ? fullRainBarrelDay
    : "Niet bekend";
  userInfo.nextRainDay = nextRainDay
    ? nextRainDay
    : "Geen regen verwacht komende 7 dagen";
  userInfo.nextRainAmount = nextRainAmount;

  // Save updated userInfo
  await userInfo.save();
};
```

Deze functie neemt de weer data en userinfo als argumenten en loopt door de komende dagen heen om te kijken bij welke dagen het zal regenen. Vervolgens telt hij dan op en rekent hij uit wanneer de ton vol is. Deze informatie wordt vervolgens opgeslagen zodat we het kunnen gebruiken. 

### Routes

GET/
```js
app.get("/", async (req, res) => {
  const currentPage = "home";
  let options = { day: "numeric", month: "long", year: "numeric" };
  let currentDate = new Date().toLocaleDateString("nl-NL", options);
  try {
    const userInfo = await UserInfo.findOne().sort("-_id").exec();

    if (userInfo) {
      const weatherData = await getWeatherData(
        52.37,
        4.89,
        "precipitation_sum",
        "Europe/Berlin"
      );

      // Check of er meer dan 1mm regen is voor animatie
      const isRaining = weatherData.daily.precipitation_sum[0] > 3;

      if (userInfo.rainBarrels == null) {
        res.render("zero", { currentDate: currentDate, isRaining: isRaining });
      } else {
        res.render("index", {
          userInfo: userInfo,
          currentDate: currentDate,
          currentPage,
          isRaining: isRaining,
        });
      }
    } else {
      res.render("zero", { currentDate: currentDate });
    }
  } catch (err) {
    console.log(err);
    res.render("error", {
      message:
        "An error occurred while processing your request. Please try again later.",
    });
  }
});
```

Deze route fetcht de meest huidige gebruikersinformatie van de database en roep de getWeatherData functie aan. Dit om de huidige weers data te krijgen en er wordt gekeken of het regent voor de animatie. Vervolgens wordt de pagina gerenderd. We checken of er een Rainbarrel is ingesteld zodat hij niet naar de onboarding gaat maar naar de homepage.

POST /firstInfo
```js
app.post("/firstInfo", async (req, res) => {
  const userInfo = new UserInfo({
    roofSurface: req.body.boardingDak,
    rainBarrels: req.body.boardingPijpen,
    waterDrains: req.body.boardingTonnen,
    rainAmount: 0,
    totalRainCollected: 0,
    rainBarrelEmptied: false,
  });

  try {
    const doc = await userInfo.save();
    await updateWeatherData();
    return res.redirect("/");
  } catch (err) {
    console.error(err);
    return res.status(500).send(err);
  }
});
```

Deze route ontvangt informatie over de gebruikers roof surface, tonnen en regenpijpen. Saved het naar de database en worden vervolgens teruggezonden naar de client.

GET /getUserInfo
```js
app.get("/getUserInfo", (req, res) => {
  UserInfo.find({}, (err, userInfos) => {
    if (err) return res.status(500).send(err);
    return res.status(200).send(userInfos);
  });
});
```

Fetcht alle gebruikersinformatie van de database en stuurt ze naar de client.

GET /empty
```js
app.get("/empty", (req, res) => {
  console.log(userInfo.rainAmount);
  if (userInfo.rainAmount > 1) {
    userInfo.rainAmount = 50;
    console.log(userInfo.rainAmount);
    res.render("empty");
  } else {
    res.render("emptyError");
  }
});
```

Zorgt ervoor dat de Regenton als hij geleegd is op 50 komt te staan. Dit is namelijk realistisch want een regenton kan nooit helemaal leeg.

GET /settings GET /Statistics.
```js
app.get("/settings", async (req, res) => {
  const currentPage = "settings";
  try {
    const userInfo = await UserInfo.findOne().sort("-_id").exec();
    res.render("settings", { userInfo: userInfo, currentPage });
  } catch (err) {
    console.log(err);
    res.status(500).send(err);
  }
});

app.get("/statistics", async (req, res) => {
  const currentPage = "statistics";
  try {
    const userInfo = await UserInfo.findOne().sort("-_id").exec();

    res.render("statistics", {
      userInfo: userInfo,
      currentPage,
      nextRainDay: userInfo.nextRainDay,
      fullRainBarrelDay: userInfo.fullRainBarrelDay,
      totalRainCollected: userInfo.totalRainCollected,
    });
  } catch (err) {
    console.log(err);
    res.status(500).send(err);
  }
});
```

Fetchen de meest huidige user informatie en renderen deze pagina's.

GET /saved GET /offline
```js
app.get("/offline", (req, res) => {
  const currentPage = "home";
  res.render("offline", { currentPage });
});

app.get("/saved", (req, res) => {
  const currentPage = "settings";
  res.render("saved", { userInfo: userInfo, currentPage });
});
```

Renderen de saved en offline pagina.

POST /edit
```js
app.post("/edit", async (req, res) => {
  const currentPage = "settings";
  try {
    const updatedUserInfo = await UserInfo.findOneAndUpdate(
      {},
      {
        roofSurface: req.body.Dakoppervlak,
        waterDrains: req.body.Regenpijpen,
        rainBarrels: req.body.Regentonnen,
      },
      {
        new: true, // returnen van de updated UserInfo
        useFindAndModify: false, // MongoDB deprecation warning omzeilen
      }
    );

    if (!updatedUserInfo) {
      return res.status(404).send();
    }

    return res.render("settings", { userInfo: updatedUserInfo, currentPage });
  } catch (error) {
    console.log(error);
    return res.status(500).send(error);
  }
});
```

Update de user dakoppervlak, regenpijpen en regentonnen in de database.

POST /empty
```js
app.post("/empty", async (req, res) => {
  try {
    console.log("Emptying the rain barrel...");
    const userInfo = await UserInfo.findOne().sort("-_id").exec();
    userInfo.rainAmount = 50;
    userInfo.rainBarrelEmptied = true;
    await userInfo.save();
    res.status(200).json({ message: "Rain barrel emptied successfully." });
  } catch (err) {
    console.error(err);
    res.status(500).send({ message: "Failed to empty the rain barrel." });
  }
});
```

Leegt de regenton en zet RainbarrelEmptied naar ture in de database.

GET /reset
```js
app.get("/reset", async (req, res) => {
  try {
    await UserInfo.deleteMany({});
    res.send("All user data has been deleted.");
  } catch (err) {
    console.log(err);
    res.status(500).send(err);
  }
});
```

Door naar deze route te gaan kunnen we alle data van de database wegschrijven zodat we weer de onboarding kunnen doorlopen.

Cron schedule
```js
cron.schedule("* * * * *", () => {
  console.log("Updating weather data...");
  updateWeatherData();
});
```

Een cron-job om nu per minuut de updateWeatherData functie uit te voeren. In het echte ontwerp zou dit eens per 24uur gebeuren.



### Resources

https://open-meteo.com/