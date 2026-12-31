# Cash Shop

Default MMORPG Kit implementation of Unity In-App Purchasing (IAP) allows you to sell digital content within your game on Google Play Store and Apple App Store.

The Product Catalog is implemented through CashShopItems, CashShopPackages and Gachas (random rewards).

> **Security: update to 1.3.0.** Up to version 1.2.0, a modified client could spend the same cash several times, see [Updating from 1.2.0](#updating-from-120). Up to version 1.1.0, a server without a receipt validator of its own accepted **any** text as a receipt. A modified client could send a cash package's ID and be given its cash for free, as often as it liked. LAN hosts never checked receipts at all. Cash shop purchases with a huge amount or an unknown currency were free too, or even added cash. If you run one of those versions, see [Updating from 1.1.0](#updating-from-110).

## Requirements

Version 1.3.0 needs OpenMMORPG v1.6.9 or later. It was tested on v1.8.3.

To sell cash packages you also need a receipt validator, see below. Without one, the server refuses every cash package purchase. Buying items with cash or gold and opening gachas work without it.

## Receipt validation

Players buy a cash package from Google or Apple on their own device, then their client sends the store's receipt to your server. Anyone can change their client, so a receipt proves nothing until your server has checked it with the store's signature or the store's own API.

For each purchase the server:

1. Asks your validator about the receipt. No validator, an error or a refusal means no cash. With no validator, the server log says `Cash package purchases are REFUSED because this server has no receipt validator`.
2. Checks that the product which was paid for is the package the client asked for.
3. Stores the transaction ID and adds the cash in one database transaction. A transaction ID which is already stored gives nothing, whichever account, character or map server it comes from.

### Adding a validator

Add a component which implements `IIAPReceiptValidator` to the game object of your map network manager (or the LAN network manager), or to a child of it. It returns an `IAPReceiptValidateResult`:

| Property | What to return |
|---|---|
| `IsSuccess` | `true` only if the store confirms the purchase |
| `ChangeCash` | The cash to give, normally `cashPackage.CashAmount` |
| `ProductId` | The product which was paid for. It must equal the package's product ID. If a store uses another ID for the product, translate it here |
| `TransactionId` | The store's ID for this purchase. It must be the same every time the same purchase is validated |

A success without `ProductId` or `TransactionId` is refused.

### What a safe validator must do

- **Check with the store.** For Google Play, ask the Google Play Developer API about the purchase token. For Apple, verify the signed transaction (JWS) up to Apple's root certificate, or ask the App Store Server API.
- **Check that it is your app**: the package name (Google) or bundle ID (Apple).
- **Check that it was paid for** and not pending, cancelled or refunded. Refuse sandbox and test purchases on your live server.
- **Take `ProductId` and `TransactionId` from what the store signed or answered.** A Unity receipt is a wrapper (`Store`, `TransactionID`, `Payload`) and only the payload is signed. A player can change everything else, including the wrapper's `TransactionID`, and use one purchase many times.
- **Always use the same ID for the same purchase**: Google's purchase token or order ID, but not sometimes one and sometimes the other, and Apple's transaction ID.
- **Refuse when unsure**: an unknown platform, an unknown format, a timeout or an exception is not a success.

### Using a web service

`RESTIAPReceiptValidator` sends the receipt to a web service of yours, so that your store keys stay off the game servers. Set its `apiUrl` and change its `secretKey`. It sends `POST {apiUrl}/internal/iap-validate` with the header `x-api-key: {secretKey}` and this JSON:

```json
{ "userId": "...", "characterId": "...", "receipt": "<the Unity receipt>", "packageId": "<the package's product ID>" }
```

For a valid receipt the service must answer with status 200 and:

```json
{ "productId": "...", "transactionId": "..." }
```

Anything else refuses the purchase. The service must do everything in the list above and refuse requests with a wrong key.

Run the service on the same machine or private network as your map servers. The kit's `RestClient` accepts any TLS certificate, so `https` does not protect this request on a public network.

**Don't use [mmorpg-kit-iap-validation-service](https://github.com/suriyun-mmorpg/mmorpg-kit-iap-validation-service) as it is** (checked in December 2026, commit `3984ce8`):

- It fails on every request from this add-on, because it needs a `platform` which the add-on doesn't send.
- For iOS with a JWS it answers success without validating anything. The code is marked `TODO`.
- It answers success without the product or transaction ID, and checks neither. It stores receipts but doesn't look for ones it has seen before.
- Anyone who can reach it can read a user's stored receipts without a key, at `/iap-validation-history/{userId}`.

Version 1.2.0 and later refuse its answers.

### Testing without a store

Add `DefaultIAPReceiptValidator` to the network manager's game object and turn on **Accept Any Receipt For Testing**. The server then accepts any text as a receipt, once. It works only in the Unity Editor and in development builds. The code isn't in other builds, so they refuse every purchase even with the option on. Don't run a public server from a development build.

## Spending cash

Buying a cash shop item with cash and opening a gacha ask the database to take the price. The database checks that the account has enough and takes it in one step (`TakeCash`), so cash can't be spent twice by requests sent at the same time or by two characters of one account on different map servers. While one request of a character is running, its other cash shop, gacha and storage requests are refused.

While the database is asked, the character can still spend and gain gold, get items, warp or disconnect. The map server checks again when the answer arrives. If the gold would go above the limit (2,147,483,647), the bag is full or the character has left the map, the player is given nothing and gets the cash back. If the database can't be reached to return it, the server logs an error with the amount and the user id, so that you can return it by hand.

If your own code sells something for cash, use `TakeCashAsync` too and give the goods only if `IsTaken` is true. Work with the gold and the items the character has after the answer, and use `CashShopPayment.IsInMap` and `CashShopPayment.ReturnCash` if you can't give the goods. The kit's `ChangeCashAsync` takes the amount without checking it.

## Database

Used receipts are kept in the table `cash_package_receipts`, with the user, character, product, cash and time. The server creates it when it starts. If your MySQL user may not create tables, create it yourself:

```sql
CREATE TABLE `cash_package_receipts` (
  `id` char(64) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
  `transactionId` text NOT NULL,
  `userId` varchar(50) NOT NULL,
  `characterId` varchar(50) NOT NULL,
  `productId` varchar(255) NOT NULL,
  `cash` int(11) NOT NULL,
  `createAt` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  KEY `userId` (`userId`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

Don't delete rows from it: a receipt whose row is gone can be used again.

A LAN host has no database and keeps used receipts in `cash_package_receipts.txt` in its persistent data folder. LAN players keep their own save files, cash included, so this can't stop a player who edits their save.

### Servers without Unity

If you run the kit's [.NET hosts](https://github.com/open-mmorpg/OpenMMORPG/tree/master/Hosts~), add this add-on's database code to them. Otherwise they don't know its requests, and every cash package, purchase with cash and gacha is refused. `$(KitDir)` is `Assets/OpenMMORPG/`.

In `MMO.NET/OpenMMORPG.MMO.NET.csproj`:

```xml
<Compile Include="$(KitDir)..\MmoKitCE_addons\Economy\CashShop\Scripts\Database\*.cs" />
<Compile Include="$(KitDir)..\MmoKitCE_addons\Economy\CashShop\Scripts\Database\Server\*.cs" />
```

In `DatabaseManager/OpenMMORPG.DatabaseManager.csproj`, for the web API:

```xml
<Compile Include="$(KitDir)..\MmoKitCE_addons\Economy\CashShop\Scripts\Database\*.cs" />
<Compile Include="$(KitDir)..\MmoKitCE_addons\Economy\CashShop\Scripts\Database\WebApi\*.cs" />
```

A database of your own must implement `GrantCashPackage` and `TakeCash`, and a database client of your own `GrantCashPackageAsync` and `TakeCashAsync`. Until it does, cash packages (the first) and purchases with cash and gachas (the second) are refused.

## Updating from 1.2.0

- Update the database server together with the map servers, or before them. A database server without this version refuses purchases with cash and gachas.
- If you run the .NET hosts, add the database code to them (see [Servers without Unity](#servers-without-unity)) or build them again. Before, cash shop items and gachas worked without it.
- If you have a database or database client of your own, implement `TakeCash` or `TakeCashAsync`.
- To look for abuse, look for accounts with negative cash. It can also be hidden, if cash was added since.
- Gold which a character spent or gained at the same moment as a purchase with cash used to be undone. Spent gold came back, so a modified client could use it to copy gold. Look for characters with very high gold too.

## Updating from 1.1.0

Do what [Updating from 1.2.0](#updating-from-120) says too.

- Update the database server together with the map servers.
- If you have your own `IIAPReceiptValidator`, return `ProductId` and `TransactionId` too. Until you do, every purchase is refused.
- If you use `RESTIAPReceiptValidator`, your service must answer with `productId` and `transactionId`.
- If you had no validator, cash packages stop working until you add one. That is intended: they were free to anyone with a modified client.
- Receipts used before the update aren't in the new table, so each could be used once more. If you kept a record of them, your validator can refuse purchases made before the update.
- To look for abuse, compare the cash your accounts received with the sales in your store reports.
- A purchase which would give a character more gold than it can hold (2,147,483,647) is now refused. Before, its gold turned negative.
- Also look for accounts and characters with very high or negative cash or gold.

## Known issues

- The UI prefabs use sprites from the old kit's UI skin, which Open MMORPG doesn't ship, so those images show blank until you assign your own.
- The in-app purchase code (`ENABLE_PURCHASING` on iOS and Android) compiles with In-App Purchasing 4.12.2, but has not been tested with a real store.
- PostgreSQL support for used receipts and for taking cash compiles but hasn't been run.

### Prerequisites

Before you begin, ensure you meet the following requirements:

- A Unity project running on a supported Unity version.
- A project linked to a Unity Project ID in the Unity Editor (Services > General Settings).

### Install the IAP package

To begin using the IAP SDK, install the In-App Purchasing package.

- In the Unity Editor, select Window > Package Manager.
- Select the Unity Registry tab.
- Search for In-App Purchasing (or com.unity.purchasing).
- Select the package, then select Install.
