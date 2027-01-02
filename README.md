# OpenStays Property Passports

OpenStays Property Passports is a hosted MCP server for short-term rentals that guests book directly with the owner.

An AI assistant can use it to search houses, apartments, cabins and villas in over 60 countries, and to read each home's Property Passport: the facts, photos and booking channels that its owner has approved. The guest then books with the owner, on the owner's own website.

The server is read-only and free to use. It needs no account, key or sign-in, and there is nothing to install.

| | |
|---|---|
| Endpoint | `https://openstays.ai/api/mcp` |
| Transport | Streamable HTTP |
| Authentication | None |
| Protocol | MCP 2026-07-28, and 2025-11-25, 2025-06-18 and 2025-03-26 |
| Name in the official MCP Registry | `ai.openstays/property-passports` |

## Tools

Both tools are read-only.

### `search_stays`

Searches public Property Passports. It searches the whole world or one country, region or town, by a property's name, and by any fact a Passport states. Every argument is optional, and each one narrows the search.

| You can ask for | Arguments |
|---|---|
| A place | `country`, `destination` |
| A property by its name | `name` |
| Size | `bedrooms` (an exact number), `minBedrooms`, `minBathrooms`, `minBeds`, `minDoubleBedrooms`, `minGuests` |
| Type of home | `propertyType`, for example villa or cottage |
| Amenities | `amenities`, for example `pool`, `sea_view`, `hot_tub`, `ev_charger` or `wheelchair_accessible` |
| House rules | `pets`, `children`, `smoking`, `events`, `weddings` |
| Who it suits | `families`, `businessTravel`, `longStays` |
| Booking terms | `maxMinimumStayNights`, `bookingConfirmation`, `cancellationCategory`, `paymentMethods` |
| Distances | `near`, for example the beach within 1 km or a 15 minute walk, as the owner states it |
| A private group | `groupCode`, only if the person gave you one |
| Dates | `checkIn` with `checkOut` |
| Budget | `maxPricePerNight` with `currency` |
| Special prices | `specialPricing`, for last minute, longer stay or set date deals |

It returns at most 10 homes at a time. Homes that state everything asked for come first. When there are more, `nextPage` gives the number of the next page.

Each result has the home's name, its place and size, photos where the owner has them, the owner's own website in `bookingUrl`, and a `passportId` that opens the full Passport.

A search by dates leaves out homes known to be booked, and says which of the others are free and which to ask about. A search by price, house rule or who a home suits also returns homes whose owner has not stated that fact. They come after the others, and `notStated` says what to ask the owner. A price is the owner's published rate and is not a live quote: the owner confirms the price and the booking.

### `get_property_passport`

Returns one Property Passport in full, by the `passportId` of a search result: every fact the owner states, the photos, and the owner's own booking channels.

The data follows the open Passport schema at https://openstays.ai/passport-schema.

## Set it up

**GitHub Copilot in VS Code.** Run **MCP: Add Server** from the Command Palette, choose **HTTP** and enter `https://openstays.ai/api/mcp`.

**GitHub Copilot with a JSON configuration.** Add the server as a remote HTTP server:

```json
{
  "mcpServers": {
    "openstays": {
      "type": "http",
      "url": "https://openstays.ai/api/mcp",
      "tools": ["*"]
    }
  }
}
```

**Claude.** Open Plugins (in some accounts it is still called Customize > Connectors), select Add, then Add custom connector, and enter `https://openstays.ai/api/mcp`. In a chat, select + > Plugins and turn OpenStays on.

**Any other MCP client.** Add `https://openstays.ai/api/mcp` as a remote server over Streamable HTTP.

No key or sign-in is asked for at any step.

## Use it

Ask your assistant for a place to stay, for example:

- "Find a villa with a pool in Portugal for eight guests that I can book directly with the owner."
- "Find a five-bedroom house with a pool and air conditioning."
- "Which homes in New Zealand accept pets?"
- "Find Canopy Wonders House in Costa Rica and tell me how to book it."

The assistant searches with `search_stays`, reads a home in full with `get_property_passport`, and sends the guest to the owner's own website to book.

## What the server does not do

It takes no bookings and no payments: guests book with the owner. It has no tool that lists every Passport, exports the catalogue or counts it. Fair-use rate limits apply to every caller.

## Privacy and support

Search details are used to answer the call and are not stored. The full account of what OpenStays keeps is at https://openstays.ai/mcp, and the privacy policy is at https://openstays.ai/privacy.

- Documentation: https://openstays.ai/mcp
- Passport schema: https://openstays.ai/passport-schema
- Terms: https://openstays.ai/terms
- Support: hello@openstays.ai

This repository holds the documentation for the hosted server. The server's source code is not published here.
