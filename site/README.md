# SalamaFarm mobile marketplace prototype

This is a standalone, browser-based design prototype for reviewing the SalamaFarm customer mobile shopping flow. It is separate from the Flutter app and does not alter app screens, APIs, or payment integrations.

## Preview

Open `index.html` in a browser. For best results, run a local static server from the `Salama_agrovet` folder:

```bash
python3 -m http.server 8080
```

Then open <http://localhost:8080/design-prototype/>. Stop the server with `Ctrl+C`.

## Click through

The bottom navigation has Home, Categories, Messages, Cart, and Profile. The SalamaFarm logo uses the existing `assets/images/salama-logo.png` brand asset. AI Scan is available from a floating action on browsing screens. Shop search and category browsing lead to product details, including product information, customer reviews, seller chat, and tap-to-call contact details. Store pages include a location preview with a Google Maps directions link for walk-in customers. Customers can select **View store** to browse that agrovet’s other products. In the cart, each agrovet has its own pickup or delivery choice. Pickup opens a nearby collection point map/list with search and region filters; delivery opens saved addresses and an add-address form. Profile includes editable contact and farm details, address book management, order history, messages, and settings. Checkout summarizes each agrovet’s fulfillment, items, delivery fees, and the combined total before the separate M-PESA payment step. Payment includes pending, success, decline, timeout, and retry states; successful payment opens a combined confirmation with a separate detail/tracking view for each agrovet. Scan includes photo selection, notes, crop/animal selection, analysis, and recommendations. Before sending a Scan case to an agrovet, the customer reviews the photo, AI guidance, product suggestion, and note and confirms sharing. In-app back buttons and the browser back button return through the screens you visited.

## Prototype notes

- The sample catalog draws product names, category groupings, and visible price examples from [Virtual Agrovet](https://agrovet.farmerstrend.co.ke/), as a local-market content reference. Examples include Coopers Triatix, Ridomil Gold, Masters Dairy Meal, and Fugo Sow & Weaner.
- The site’s prices and promotions can change. Price labels in this prototype are reference examples only; variable-price products show a range and use its lower value for the illustrative cart estimate until the customer chooses a size.
- Agrovet names, locations, distances, ratings, stock, delivery fees, addresses, and order details are sample SalamaFarm content. They are not listings or inventory from the reference website.
- Product descriptions and suitability have not been verified against a live catalog. The prototype is for design review and must not be used as product or treatment guidance.
- Photo selection stays in the browser. Camera capture, AI analysis, live stock, pickup point lookup, sending chat messages to shops, and M-PESA are not connected.
- Scan results and chat content are illustrative sample states, not diagnosis or treatment advice.
- The map preview and customer reviews section are layout elements. Replace the location with each agrovet’s verified address and add customer-submitted product reviews as they become available.
- Product photos are existing SalamaFarm assets. Brand colors and Poppins typography are drawn from the Flutter app theme.
- This is an exploration artifact. Approved screens can later be recreated as editable Penpot designs before implementation in Flutter.
