# 3d-unity-till

What a till knows: receipts with lines, how each was paid, and a cash drawer that is opened with a float and counted at the end. Plain C# without a scene, words or prices, so any shop game can use it.

### Install

In Unity open Window > Package Manager > + > Add package from git URL and enter the URL with the version tag:

```text
https://github.com/IT-Kamianets/3d-unity-till.git#v<version>
```

or add it to `Packages/manifest.json` of the game (pin a tag, never a branch):

```json
{
  "dependencies": {
    "com.itkamianets.3d-unity-till": "https://github.com/IT-Kamianets/3d-unity-till.git#v0.1.0"
  }
}
```

The versions are listed on the [releases page](https://github.com/IT-Kamianets/3d-unity-till/releases) with their changelog. Unity needs 6000.7 or newer.

### Logic

```csharp
var receipt = book.Next();            // a new receipt with its own number; the oldest is reused when the book is full
receipt.Tick = now;
receipt.Add("latte", 95);
receipt.Pay(PaymentKind.Cash);        // Total = lines less discount
drawer.Take(receipt.Total);

var difference = drawer.Close(out var counted);   // below zero: money is missing
```

- `ReceiptBook` keeps the latest receipts (200 unless you say otherwise). `SentNumber` is for real till software: everything after it was not sent yet.
- `Drawer.Expected` is what the receipts say, `Drawer.Money` what is really there. Theft and wrong change alter only `Money`.

The game decides who pays how, what a fee is, and what a difference means.

### Status

Used by Coffee Shop Business Simulator.
