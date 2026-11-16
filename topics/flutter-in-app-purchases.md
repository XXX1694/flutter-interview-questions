# In-App Purchases in Flutter interview questions

in_app_purchase and RevenueCat, product types, the purchase stream, restores, subscription states, trials, server notifications, store rules, testing. Middle · 18 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/flutter-in-app-purchases/)** · [All Flutter topics](../README.md#all-topics)

### 1. Your app sells a premium plan, a printed photo book and a booked yoga class. Which must go through App Store and Google Play billing, and which can use Stripe?

Anything unlocked and used inside the app (the premium plan) must use the store's billing. Physical goods and services used outside the app (the photo book, a class at the studio) must not: they go through Stripe, Apple Pay or Google Pay.

[Full answer →](https://irbisa.com/topic/flutter-in-app-purchases/#q-73801)

### 2. What is the difference between consumable, non-consumable and auto-renewable subscription products, and what does each one oblige the app to do?

A consumable (coins, a hint pack) is used up and can be bought again, a non-consumable (lifetime premium, ad removal) is bought once and owned for good, and a subscription renews every period until cancelled. Each type changes what you must store, restore and track.

[Full answer →](https://irbisa.com/topic/flutter-in-app-purchases/#q-73802)

### 3. Walk through a purchase with the `in_app_purchase` plugin: `queryProductDetails`, `buyNonConsumable`, `purchaseStream` and `completePurchase`. What does each step do?

Listen to `purchaseStream` at startup, load products with `queryProductDetails`, open the store sheet with `buyNonConsumable`, handle the result when it arrives on the stream, and call `completePurchase` once the content is granted.

[Full answer →](https://irbisa.com/topic/flutter-in-app-purchases/#q-73803)

### 4. `queryProductDetails` returns every id in `notFoundIDs` on a real device. What do you check on each store?

The store does not know those products for this app, this build or this account yet. It is almost always setup rather than code: an unsigned agreement, a product that is not ready, a mismatched bundle id or package name, or an app Play has never seen.

[Full answer →](https://irbisa.com/topic/flutter-in-app-purchases/#q-73804)

### 5. Find the bug: a purchase made just before the app was killed never unlocks anything, and Google Play refunds it three days later.

```dart
class _PaywallState extends State<Paywall> {
  late final StreamSubscription<List<PurchaseDetails>> _sub;
  @override
  void initState() {
    super.initState();
    _sub = InAppPurchase.instance.purchaseStream.listen((purchases) async {
      for (final p in purchases.where((p) => p.status == PurchaseStatus.purchased)) {
        await api.grant(p.verificationData.serverVerificationData);
        await InAppPurchase.instance.completePurchase(p);
      }
    });
  }
  @override
  void dispose() { _sub.cancel(); super.dispose(); }
  @override Widget build(BuildContext context) => const PlanList(); // Buy: buyNonConsumable
}
```

The only purchase listener lives on the paywall and dies with it, and on Android nothing ever delivers that purchase again. Play never receives an acknowledgement, so after three days it refunds the user and revokes the purchase.

[Full answer →](https://irbisa.com/topic/flutter-in-app-purchases/#q-73805)

### 6. What does `PurchaseStatus.pending` mean (Ask to Buy, a cash payment), and what should the paywall do while a purchase stays pending?

The user finished the store sheet, but no money has moved yet: a parent must approve an Ask to Buy request, or a cash or bank payment has not cleared. Show a calm waiting state, grant nothing, and handle the real result whenever it arrives, even days later.

[Full answer →](https://irbisa.com/topic/flutter-in-app-purchases/#q-73806)

### 7. Find the bug: after a flaky connection, a user who bought 500 coins once has 1,000 in their balance.

```dart
// Dio has a retry interceptor: a timed-out request is sent again, up to 3 times
Future<void> onPurchase(PurchaseDetails p) async {
  if (p.status != PurchaseStatus.purchased) return;
  final res = await dio.post('/wallet/add', data: {'coins': 500});
  wallet.balance = res.data['balance'] as int;
  await InAppPurchase.instance.completePurchase(p);
}
```

The request says "add 500" and nothing about which purchase it pays for, so the server cannot tell a retry from a new purchase. A timed-out request that had in fact succeeded is sent again, or the store redelivers the unfinished purchase, and every copy adds 500.

[Full answer →](https://irbisa.com/topic/flutter-in-app-purchases/#q-73807)

### 8. How do you implement Restore Purchases on iOS and Android, and why does App Review reject a paid app without a restore option?

Restore re-reads what the store account already owns and sends it through the same verify-and-grant path as a new purchase. Apple requires a way to do it (guideline 3.1.1), because a user on a new iPhone or after a reinstall must not pay twice.

[Full answer →](https://irbisa.com/topic/flutter-in-app-purchases/#q-73808)

### 9. How does the app know at launch that the user is still subscribed, and what should it show offline or when your server is down?

It asks your server, which has heard every renewal and refund from the stores, and caches the answer with its expiry date. Offline, it keeps showing premium until that cached date passes: the user has paid for that period.

[Full answer →](https://irbisa.com/topic/flutter-in-app-purchases/#q-73809)

### 10. `in_app_purchase` or RevenueCat's `purchases_flutter`: what does RevenueCat take off your hands, and what does it cost you?

RevenueCat replaces the server half you would otherwise build: purchase verification with both stores, server notifications, subscription states and one entitlement across platforms. You pay a revenue share above a free tier, and a vendor sits between you and your purchase data.

[Full answer →](https://irbisa.com/topic/flutter-in-app-purchases/#q-73810)

### 11. This paywall builds its price label from `rawPrice`. What do users outside the US see, and how should the price be shown?

```dart
// yearly: the ProductDetails for 'pro_yearly' from queryProductDetails
Widget yearlyPriceLabel(ProductDetails yearly) {
  final perMonth = yearly.rawPrice / 12;
  return Text('Just \$${perMonth.toStringAsFixed(2)} a month');
}
```

Every user sees a dollar sign in front of their own storefront's number: a German subscriber paying 59,99 € a year reads "Just $5.00 a month", a Japanese one paying ¥7,000 reads "Just $583.33 a month". The amount actually charged appears nowhere.

[Full answer →](https://irbisa.com/topic/flutter-in-app-purchases/#q-73811)

### 12. How do you offer a 7-day free trial only to users who are eligible for it, on both the App Store and Google Play?

Set the trial up in each store and let the store decide who gets it: Google Play returns only the offers this user may buy, and on iOS you ask StoreKit before showing trial copy. The paywall promises a trial only when that check says yes.

[Full answer →](https://irbisa.com/topic/flutter-in-app-purchases/#q-73812)

### 13. A subscriber's card expires before renewal. Which states (grace period, billing retry, account hold, expired) do they pass through, and what does the app show in each?

The store keeps trying to charge the card for up to 60 days. During a grace period the user keeps access and the app asks them to fix the payment; after it, access stops while the retries go on; a successful retry brings access back, otherwise the subscription expires.

[Full answer →](https://irbisa.com/topic/flutter-in-app-purchases/#q-73813)

### 14. Renewals, cancellations and refunds happen while your app is closed. How does your backend hear about them, and why can't the app be the one that reports them?

Each store calls your server: Apple sends signed App Store Server Notifications V2 to your URL, and Google publishes Real-time Developer Notifications to a Cloud Pub/Sub topic. The app cannot be the reporter: it may not run for weeks, and when it does, it runs code the user controls.

[Full answer →](https://irbisa.com/topic/flutter-in-app-purchases/#q-73814)

### 15. How do you test purchases without spending money: sandbox accounts, StoreKit configuration files, Play license testers, and what will none of them reproduce?

On iOS, start with a StoreKit configuration file in Xcode, then sandbox accounts and TestFlight against the real products; on Android, add license testers in Play Console and buy the real products. None of them reproduces real banks, real refunds or production timing.

[Full answer →](https://irbisa.com/topic/flutter-in-app-purchases/#q-73815)

### 16. A user subscribes on their iPhone, then signs in on your Android app and website. Where does the subscription live, and how does each platform learn about it?

The purchase lives in Apple's system, but the entitlement has to live on your server, keyed by your account id. The iOS purchase is tied to that account when it is made, and Android and the web ask your server, because Google Play has never heard of it.

[Full answer →](https://irbisa.com/topic/flutter-in-app-purchases/#q-73816)

### 17. How do you move a subscriber from monthly to yearly on both stores, and what happens to the old subscription and the money already paid?

Sell it as a plan change, never as a second purchase. On iOS both plans sit in one subscription group and StoreKit swaps them; on Android you pass the current purchase in `ChangeSubscriptionParam` with a replacement mode, and Play credits or charges the difference.

[Full answer →](https://irbisa.com/topic/flutter-in-app-purchases/#q-73817)

### 18. Product wants to test three paywall designs and two prices. What has to exist in the app and on the server, and why can't you change a live product's price per user?

A store price belongs to a product and a country, never to a user, so every tested price is its own product id. The server assigns each user a variant once, the paywall renders the layout and products that variant names, and the result is measured from verified transactions, not from taps.

[Full answer →](https://irbisa.com/topic/flutter-in-app-purchases/#q-73818)
