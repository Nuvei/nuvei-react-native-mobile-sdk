# react-native-nuvei

## Installation

With yarn:

```sh
yarn add react-native-nuvei
```

With npm:

```sh
npm install react-native-nuvei
```

For iOS you need to install pods:

```sh
cd ios && pod install
```

## Dependencies

Native modules need to be installed so they can link to the SDK.

With yarn:

```sh
yarn add uuid react-native-device-info react-native-webview @react-native-async-storage/async-storage@^2.2.0 @react-native-community/checkbox @react-native-picker/picker react-native-localize react-native-network-info react-native-quick-crypto react-native-get-random-values jose
```

With npm:

```sh
npm install uuid react-native-device-info react-native-webview @react-native-async-storage/async-storage@^2.2.0 @react-native-community/checkbox @react-native-picker/picker react-native-localize react-native-network-info react-native-quick-crypto react-native-get-random-values jose
```

For iOS you need to install pods:

```sh
cd ios && pod install
```

## Setup

Import the provider and wrap your application with it. The SDK relies on this context, so it must be accessible throughout your app.

```sh
import { NuveiProvider } from 'react-native-nuvei';

export default function App() {
  return (
    <NuveiProvider>
      <YourApp />
    </NuveiProvider>
  );
}
```

**NuveiProvider props**

- **children:** ReactNode — Required. The app subtree that needs access to the Nuvei SDK context. Example: `<NuveiProvider>{children}</NuveiProvider>`.
- **environment:** `EnvironmentEnum` — Sets the Nuvei environment; Import it with `import { EnvironmentEnum } from 'react-native-nuvei'` and use like: `<NuveiProvider environment={EnvironmentEnum.STAGING}>`.
- **blockCards:** `BlockCardsType[]` — Optional. An array of block rules (each rule is an array of strings, e.g. `['visa', 'isPrepaid']`). If a user's card matches any rule, the payment fields will display a validation error. See the "Blocked Cards" section below for an example.

### Blocked Cards

You can configure the SDK to block specific credit cards by passing the `blockCards` prop to the `NuveiProvider`.
The `blockCards` prop accepts an array of rules, where each rule is an array of strings representing card numbers or bin prefixes to block. If the user's card matches any of these rules, the payment fields will display a validation error.

```tsx
import { NuveiProvider } from 'react-native-nuvei';

export default function App() {
  const blockedRules = [
    ['visa', 'isPrepaid'],
    ['mastercard', 'debit']
  ];

  return (
    <NuveiProvider blockCards={blockedRules}>
      <YourApp />
    </NuveiProvider>
  );
}
```

By default, the SDK generates an error description based on the blocked rule. You can override this error message by providing the `errorMessageCustomisation` property inside the `i18NLabels` object through your `uiSettings` (for `NuveiFields`) or `simplyConnectI18NSettings` (for `Simply Connect`).

### Open Order

Before initiating a payment, you need to fetch the order details using Nuvei's **openOrder** API.

**API Reference:**  
https://docs.nuvei.com/api/main/indexMain_v1_0.html?json#openOrder

The response from this request of type OrderResponse will be passed to the payment component of your choice and will be referred to as the **order** throughout the documentation.

**Make sure the response includes:**

- **status = "SUCCESS"**
- **sessionToken**

Without these values, the payment flow will not proceed.

## Nuvei Fields

### Description

Nuvei fields is a component for paying with card. It includes the following fields: cardholder name, card number, expiry date, cvv and button, that triggers the payment.

### Integration

Import the component:

```sh
import { NuveiFields } from 'react-native-nuvei';
```

The component expects the following props:

```tsx

type Props = {
  paymentSettings?: Partial<PaymentSettings>;
  transactionDetails: TransactionDetails;
  uiSettings: UiSettings;
  onSuccess: (response: any) => void;
  onFail: (response: any) => void;
  onInputUpdated?: (
    hasFocus: boolean,
    expMonth: string,
    expYear: string
  ) => void;
  onInputValidated?: (errors: string[]) => void;
  onCardDetailsUpdated?: (
    output: any,
    error: {
      result: string;
      errorCode: number;
      errorDescription: string;
      rawResult: {};
    } | null
  ) => void;
  forceWebChallenge: boolean;
};

```

**onInputValidatedType** – a callback function invoked whenever input validation occurs.  
It receives one parameter: an array of strings containing the validation errors.

**onCardDetailsUpdated** – a callback function invoked when a credit card number is validated.  
It receives two parameters: **output** and **error**.

- **output** contains the response from `getCardDetails.do` when the lookup succeeds.
- **error** contains an error object if the lookup fails, in which case **output** will be `null`.

**ColorType** also accepts any valid hex color value (e.g. #FFFFFF, #000000).

**i18NLabels** object customizes the labels, placeholders and error messages of the fields.

### Custom hooks

- `useNuveiFieldsPay` hook returns a handler function that triggers the full payment process for the fields. It runs validation and uses the `initPayment` API to complete the transaction, automatically invoking your provided `onSuccess` or `onFail` callbacks.

```tsx
import { useNuveiFieldsPay } from 'react-native-nuvei';

const payHandler = useNuveiFieldsPay();

return (
  <View>
    <NuveiFields {...yourProps} />
    <Button title="Pay" onPress={payHandler} />
  </View>
);
```

- `useValidateFields` hook return a function that when called will validate the card filled in the fields. It returns `true` if the validation was successful and `false` if there was some error.

- `useTokenize` hook return a function that when called will create token with which you can create payment. From the return value you can get the token or handle an error if there is so.

```tsx
import { useValidateFields, useTokenize } from 'react-native-nuvei';

const tokenize = useTokenize();
const validate = useValidateFields();

const getToken = async () => {
  try {
    const response = await tokenize();
    console.log('Tokenized payment method token:', response.ccTempToken);
  } catch (error) {
    // Handle the error if there is so.
    console.error('Tokenize failed:', error);
  }
}

```

## Simply Connect

**Simply Connect** is a full-screen component that displays multiple payment methods such as Google Pay, Apple Pay, credit/debit cards, bank transfers, PayPal, and more.  
It also allows users to save their payment methods for faster checkout in the future. Saved payment methods are shown on the same screen.

Because this component is intended to take over the full screen, the SDK does **not** handle navigation.  
You need to import the component and register it in your own navigation flow. The example below uses `@react-navigation/stack`:

```sh
import { SimplyConnectScreen } from 'react-native-nuvei';

<Stack.Screen
    name="SimplyConnectScreen"
    component={SimplyConnectScreen}
    options={{ title: 'Simply Connect' }}
/>
```

Import **useCheckout** hook. IT accepts the following parameters:

- settings: UseCheckoutSettingsType
- countryCode: string
- navigate: () => void - function that navigates to the Simply connect screen
- onSuccess: () => void - callback for success
- onFail: (error: { errorCode?: number; reason: string }) => void - callback for error
- checkoutI18NFields?: i18NFieldsType - optional customization of the labels, placeholders and the error messages

The hook returns a function that needs to be called when the user wants to proceed to checkout.

type i18NFieldsType = {
  cardHolderNameTitle: string;
  cardHolderNamePlaceholder: string;
  cardNumberTitle: string;
  cardNumberPlaceholder: string;
  expirationDateTitle: string;
  expirationDatePlaceholder: string;
  cvvTitle: string;
  cvvPlaceholder: string;
  cvvPlaceholderAmex: string;
  installmentsProgramTitle: string;
  singlePaymentText: string;
  deferredWithInterestText: string;
  deferredWithoutInterestText: string;
  deferredWithoutInterestAndGraceText: string;
  numberOfInstallmentsTitle: string;
  personalIdTitle: string;
  personalIdPlaceholder: string;
  saveDetailsText: string;
  payButtonTitle: string;
  numberEmpty: string;
  creditCardInvalid: string;
  expiryEmpty: string;
  expiryInvalid: string;
  cvvEmpty: string;
  cvvInvalid: string;
  holderNameEmpty: string;
  holderNameInvalid: string;
  nationalityIdEmpty: string;
  nationalityIdInvalid: string;
};

```tsx
const useCheckout = (
  settings: {
    forceWebChallenge: boolean;
    enableInstallments?: boolean;
    requirePersonalId?: boolean;
  },
  countryCode: string,
  navigate: () => void,
  onSuccess: () => void,
  onFail: (error: { errorCode?: number; reason: string }) => void,
  checkoutI18NFields?: i18NFieldsType
)
```

The function accepts the `nvPayment` object as a parameter.
```sh
const checkout = useCheckout(
    settings,
    countryCode,
    navigate,
    onSuccess,
    onFail,
    checkoutI18NFields
)

checkout( nvPayment: NVPaymentCheckout )
```

Simple example using again `@react-navigation/stack`:

```sh
import { useNavigation } from '@react-navigation/native';

const navigation = useNavigation();

const checkout = useCheckout(
    {
      forceWebChallenge: false,
      enableInstallments: false,
      requirePersonalId: false,
    },
    'US',
    () => navigation.navigate('SimplyConnectScreen'),
    () => {console.log('Successful payment!')},
    (error) => {console.log('Error while paying', error)},
    i18nFields, //your settings here
);

<Button onPress={() => checkout(nvPayment)}>Checkout</Button>
```

Alternatively you can use the `SimplyConnectScreen` component in a Modal.

```sh
import { SimplyConnectScreen } from 'react-native-nuvei';
const [visible, setVisible] = useState(false);

<Modal visible={visible}>
    <SimplyConnectScreen />
</Modal>

const checkout = useCheckout(
    ...,
    () => setVisible(true),
    ...
);

<Button onPress={() => checkout(nvPayment)}>Checkout</Button>  
```


## Google pay

To add google pay you need to import the component. It is a button that on click it triggers tyh payment.

```sh
import { GooglePayButton } from 'react-native-nuvei';

<GooglePayButton
    nvPayment={nvPayment}
    countryCode={countryCode}
    onSuccess={() => console.log('Successful payment!')}
    onError={(error) =>{console.log('Error while paying.', error)}}
/>
```

It accepts the following props:

- nvPayment: NVPaymentGooglePay
- countryCode: string
- onSuccess: function that triggers when the payment is successful
- onError: function that triggers when there is an error

## Apple pay

To add google pay you need to import the component. It is a button that on click it triggers tyh payment.

```sh
import { ApplePayButton } from 'react-native-nuvei';

<ApplePayButton
    nvPayment={nvPayment}
    countryCode={countryCode}
    onSuccess={onSuccess}
    onError={onError}
    applePayMerchantId={applePayMerchantId}
/>
```

It accepts the following props:

- nvPayment: NVPaymentApplePay
- countryCode: string
- onSuccess: function that triggers when the payment is successful
- onError: function that triggers when there is an error
- applePayMerchantId: string

## License

MIT

---

Made with [create-react-native-library](https://github.com/callstack/react-native-builder-bob)
