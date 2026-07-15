# Wearable Lite Clickers (Mark highlight during match)

## Option1: Lite Button Clicker (wearable iot hardware by litemoment, $)
   - [Sync Lites](https://www.youtube.com/watch?v=5E7Kuq2Ddmg)
   - [Long Recording and Click Lites Button](https://youtu.be/shwZkDVd3Sw)

## Option 2: webapp.litemoment.com (Web Service, Free)
   - [webapp howto](https://www.youtube.com/watch?v=GRSLn9p5Zzw)

## Option 3: litemoment NX app (Phone App, Free)
   - [Clicker/Agent mode screen button]
---

# Option 4: Flic 2 (3rd‑party IoT hardware, $)

Flic Smart Button Official Website: [www.flic.io](http://www.flic.io/)

## 1. Install the Flic App

Download and install the Flic app on iOS or Android, and follow the official instructions to set up the connection. You will see your button under the **Phone** tab in the Flic app.

## 2. Prepare a Base64 Encoding Tool

- **iOS**: Download "Base64 Encoder Decoder" by Ahmad Sattar (contains ads).
- **Android**: Download "Base64 Encoder/Decoder" by Michael Mykhailyk (ad‑free).
- Or use an online tool: [base64encode.org](http://base64encode.org)

## 3. Register an Account

Register as a user at [webapp.litemoment.com](http://webapp.litemoment.com/). Remember the username and password you just created.

## 4. Generate the Authorization String

1. Combine your username and password with a colon, e.g. `username:password` (example: `publite:publite`).
2. Encode this string in Base64.
3. Prefix the encoded result with `Basic ` (note the trailing space) to obtain the final Authorization string.

**Example:**

- Original string: `publite:publite`
- Base64 encoded: `cHVibGl0ZTpwdWJsaXRl`
- Final Authorization string: `Basic cHVibGl0ZTpwdWJsaXRl`

## 5. Configure the Click Action in the Flic App

1. Open the Flic app and tap the specific Flic button you want to configure.
2. Select a trigger gesture (Click, Double Click, or Hold) and tap the **+** icon.
3. Choose **Internet Request**, then select **HTTP Post** (as required by the endpoint).

**Body Text Configuration:**

```
eventType=LITE&eventTS=0&devTS=0&devSN=FLIC0313&batLevel=0&evtSource=0&evtCount=0
```

> You can use `LITE`, `VAR`, and `HADD` for single click, double click, and hold actions respectively on the Flic 2.

---

**References:**

- [Flic HTTP Request with Authentication](https://www.sage.uk.net/field-notes/flic-http-request-with-authentication/)
- [Flic Start Guide](https://flic.io/start)
- [SIGNL4 Flic Integration](https://docs.signl4.com/integrations/flic/flic.html)
<img width="800" alt="Flic config" src="https://github.com/litemoment/litemoment-scripts/assets/1862669/86218dd1-7bdd-4a9b-bc2c-2da662e93f7b" />

