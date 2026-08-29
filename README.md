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
yarn add uuid react-native-device-info react-native-webview @react-native-async-storage/async-storage@^2.2.0 @react-native-community/checkbox @react-native-picker/picker react-native-localize react-native-network-info react-native-get-random-values jose
```

With npm:

```sh
npm install uuid react-native-device-info react-native-webview @react-native-async-storage/async-storage@^2.2.0 @react-native-community/checkbox @react-native-picker/picker react-native-localize react-native-network-info react-native-get-random-values jose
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
  transactionDetails: TransactionDetails;
  uiSettings: UiSettings;
  onSuccess: (response: any) => void;
  onFail: (response: any) => void;
  forceWebChallenge: boolean;
  callbacks?: {
    onPaymentFormChange?: (payload: OnPaymentFormChangePayload) => void;
    onFormValidated?: (payload: OnFormValidatedPayload) => void;
    onInputUpdated?: (
      hasFocus: boolean,
      expMonth: string,
      expYear: string
    ) => void;
    onInputValidated?: (errors: string[]) => void;
  };
};

```

**transactionDetails** – an object of type `TransactionDetails` describing the transaction. Example:

```tsx
import { type TransactionDetails } from 'react-native-nuvei';

const transactionDetails: TransactionDetails = {
  sessionToken: 'YOUR_SESSION_TOKEN',
  merchantId: 'YOUR_MERCHANT_ID',
  merchantSiteId: 'YOUR_MERCHANT_SITE_ID',
};
```

`TransactionDetails` accepts the following fields (only `sessionToken`, `merchantId` and `merchantSiteId` are required, all other fields are optional):

```ts
type TransactionDetails = {
  sessionToken: string;
  merchantId: string;
  merchantSiteId: string;
  amount?: string;
  currency?: string;
  clientRequestId?: string;
  googlePayGateway?: string;
  googlePayGatewayMerchantId?: string;
  googlePayMerchantId?: string;
  googlePayMerchantName?: string;
  requestTimeout?: number;
  timeout?: number;
  userTokenId?: string;
  webMasterId?: string;
  sourceApplication?: SourceApplication;
  relatedTransactionId?: string;
  clientUniqueId?: string;
  customData?: string;
  billingAddress?: {
    addressMatch?: string;
    city?: string;
    country?: string;
    address?: string;
    addressLine2?: string;
    addressLine3?: string;
    zip?: string;
    state?: string;
    email?: string;
    phone?: string;
    cell?: string;
    firstName?: string;
    lastName?: string;
    county?: string;
    homePhone?: string;
    workPhone?: string;
  };
  shippingAddress?: {
    addressMatch?: string;
    city?: string;
    country?: string;
    address?: string;
    zip?: string;
    state?: string;
    email?: string;
    phone?: string;
    cell?: string;
    firstName?: string;
    lastName?: string;
    shippingCounty?: string;
    shipAddressLine2?: string;
    shipAddressLine3?: string;
  };
  userDetails?: {
    firstName?: string;
    lastName?: string;
    address?: string;
    zip?: string;
    state?: string;
    email?: string;
    phone?: string;
    city?: string;
    country?: string;
    county?: string;
  };
  merchantDetails?: {
    customField1?: string;
    customField2?: string;
    customField3?: string;
    customField4?: string;
    customField5?: string;
    customField6?: string;
    customField7?: string;
    customField8?: string;
    customField9?: string;
    customField10?: string;
    customField11?: string;
    customField12?: string;
    customField13?: string;
    customField14?: string;
    customField15?: string;
  };
  dynamicDescriptor?: {
    merchantName?: string;
    merchantPhone?: string;
    merchantEmail?: string;
    merchantCountry?: string;
  };
  addendums?: {
    localPayment?: {
      nationalId?: string;
      installmentType?: string;
      numberOfInstallments?: string;
    };
  };
};
```

**uiSettings** – an object of type `UiSettings` used to customize the appearance and labels of the fields. All fields are required. Example:

```tsx
import { type UiSettings } from 'react-native-nuvei';

const uiSettings: UiSettings = {
  customFonts: false,
  backgroundColor: 'transparent',
  borderColor: '#7e7e7e',
  borderWidth: 1,
  cornerRadius: 8,
  labelFontSize: 14,
  labelFontColor: 'black',
  fieldFontSize: 14,
  fieldFontColor: 'black',
  fieldBackgroundColor: 'transparent',
  placeholderFontColor: '#7e7e7e',
  fieldBorderColor: '#7e7e7e',
  fieldBorderWidth: 1,
  fieldCornerRadius: 8,
  errorFontSize: 12,
  errorFontColor: 'red',
  i18NTextManagement: false,
  i18NLabels: {
    cardHolderNameTitle: 'Cardholder name',
    cardHolderNamePlaceholder: 'John Doe',
    cardNumberTitle: 'Card number',
    cardNumberPlaceholder: '0000 0000 0000 0000',
    expirationDateTitle: 'Expiry date',
    expirationDatePlaceholder: 'MM/YY',
    cvvTitle: 'CVV',
    cvvPlaceholder: '000',
    cvvPlaceholderAmex: '0000',
    numberEmpty: 'Card number is required',
    creditCardInvalid: 'Card number is invalid',
    expiryEmpty: 'Expiry date is required',
    expiryInvalid: 'Expiry date is invalid',
    cvvEmpty: 'CVV is required',
    cvvInvalid: 'CVV is invalid',
    holderNameEmpty: 'Cardholder name is required',
    holderNameInvalid: 'Cardholder name is invalid',
    errorMessageCustomisation: 'Something went wrong',
  },
  getCardDetailsManagement: false,
  cardBrand: '',
  cardBrandError: '',
  requestError: '',
};
```

`UiSettings` has the following structure:

```ts
type ColorType =
  | 'black'
  | '#7e7e7e'
  | 'green'
  | 'yellow'
  | 'blue'
  | 'red'
  | 'transparent'; // also accepts any valid hex color value (e.g. #FFFFFF)

type UiSettings = {
  customFonts: boolean;

  backgroundColor: ColorType;
  borderColor: ColorType;
  borderWidth: number;
  cornerRadius: number;
  labelFontSize: number;
  labelFontColor: ColorType;
  fieldFontSize: number;
  fieldFontColor: ColorType;
  fieldBackgroundColor: ColorType;
  placeholderFontColor: ColorType;
  fieldBorderColor: ColorType;
  fieldBorderWidth: number;
  fieldCornerRadius: number;
  errorFontSize: number;
  errorFontColor: ColorType;

  i18NTextManagement: boolean;
  i18NLabels: {
    cardHolderNameTitle: string;
    cardHolderNamePlaceholder: string;
    cardNumberTitle: string;
    cardNumberPlaceholder: string;
    expirationDateTitle: string;
    expirationDatePlaceholder: string;
    cvvTitle: string;
    cvvPlaceholder: string;
    cvvPlaceholderAmex: string;
    numberEmpty: string;
    creditCardInvalid: string;
    expiryEmpty: string;
    expiryInvalid: string;
    cvvEmpty: string;
    cvvInvalid: string;
    holderNameEmpty: string;
    holderNameInvalid: string;
    errorMessageCustomisation: string;
  };
  getCardDetailsManagement: boolean;
  cardBrand: string;
  cardBrandError: string;
  requestError: string;
};
```

**onInputValidated** – a callback function invoked whenever input validation occurs.  
It receives one parameter: an array of strings containing the validation errors.

**onPaymentFormChange** – a callback function invoked when a payment form field gains or loses focus. It receives one parameter of type `OnPaymentFormChangePayload`:
- **pm** (string): The payment method name (e.g., `'cc_card'`).
- **label** (string): The localized label/name of the input field (e.g., `'Cardholder name'`, `'Card number'`, `'Expiry date'`, `'CVV'`).
- **action** ('focus' | 'blur'): The action type.
- **oldValue** (string): The field value before the action (card number is masked).
- **newValue** (string): The field value after the action (card number is masked).
- **validation** (string | null): The field error message if invalid; otherwise `null`.
- **paste** (boolean): `true` if the value was paste; otherwise `false`.

**onFormValidated** – a callback function invoked when the validation status of the form changes. It receives one parameter of type `OnFormValidatedPayload`:
- **isFormValid** (boolean): `true` if all fields in the form are valid; otherwise `false`.
- **invalidFields** (string[]): An array of invalid field keys. Possible keys include: `'ccNameOnCard'`, `'ccCardNumber'`, `'ccExpYear'`, `'ccCVV'`.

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

- `payWithCcTempToken` is a utility function used to process a payment using a temporary token (`ccTempToken`) obtained via `useTokenize` instead of raw card details.

  **Signature:**
  ```typescript
  payWithCcTempToken(
    body: NVPaymentBodyWithCcTempToken, 
    onError: (error: any) => void
  ): Promise<any>
  ```

  **Parameters:**
  - `body` (`NVPaymentBodyWithCcTempToken`): The transaction configuration. Must contain `ccTempToken` in `paymentOption.card` instead of raw card details.
  - `onError` (`(error: any) => void`): Callback triggered if the initial payment setup, 3D secure check, or final payment processing fails.

  **Example:**
  ```tsx
  import { useTokenize, payWithCcTempToken } from 'react-native-nuvei';

  const tokenize = useTokenize();

  const handleTokenizeAndPay = async () => {
    try {
      const tokenizeRes = await tokenize();
      const ccTempToken = tokenizeRes.ccTempToken;

      const paymentBody = {
        sessionToken: 'YOUR_SESSION_TOKEN',
        merchantId: 'YOUR_MERCHANT_ID',
        merchantSiteId: 'YOUR_MERCHANT_SITE_ID',
        amount: '10.00',
        currency: 'USD',
        paymentOption: {
          card: {
            ccTempToken,
            cardHolderName: 'John Doe',
          },
        },
      };

      const paymentResult = await payWithCcTempToken(
        paymentBody,
        (error) => {
          console.error('Payment failed:', error);
        }
      );

      if (paymentResult) {
        console.log('Payment successful:', paymentResult);
      }
    } catch (error) {
      console.error('Tokenization failed:', error);
    }
  };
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

Import **useCheckout** hook. It accepts the following parameters:

- settings: UseCheckoutSettingsType
- countryCode: string
- navigate: () => void - function that navigates to the Simply connect screen
- onSuccess: () => void - callback for success
- onFail: (error: { errorCode?: number; reason: string }) => void - callback for error
- callbacks: { onPaymentFormChange?: (payload: OnPaymentFormChangePayload) => void; onFormValidated?: (payload: OnFormValidatedPayload) => void; } | null - optional callbacks for form changes and validation status (behaves identically to the Nuvei Fields callbacks described above)
- checkoutI18NFields?: i18NFieldsType - optional customization of the labels, placeholders and the error messages

**settings** – an object of type `UseCheckoutSettingsType`. Only `forceWebChallenge` is required. Example:

```tsx
import { type UseCheckoutSettingsType } from 'react-native-nuvei';

const settings: UseCheckoutSettingsType = {
  forceWebChallenge: false,
};
```

`UseCheckoutSettingsType` has the following structure:

```ts
type UseCheckoutSettingsType = {
  forceWebChallenge: boolean;
  enableInstallments?: boolean;
  requirePersonalId?: boolean;
};
```

```ts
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
```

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
  callbacks: {
    onPaymentFormChange?: (payload: OnPaymentFormChangePayload) => void;
    onFormValidated?: (payload: OnFormValidatedPayload) => void;
  } | null,
  checkoutI18NFields?: i18NFieldsType
)
```
The hook returns a function that needs to be called when the user wants to proceed to checkout.

The function accepts the `nvPayment` object as a parameter.
```sh
const checkout = useCheckout(
    settings,
    countryCode,
    navigate,
    onSuccess,
    onFail,
    callbacks,
    checkoutI18NFields
)

checkout( nvPayment: NVPaymentCheckout )
```

**nvPayment** – an object of type `NVPaymentCheckout`. Only `sessionToken`, `merchantId`, `merchantSiteId`, `amount` and `currency` are required. Example:

```tsx
import { type NVPaymentCheckout } from 'react-native-nuvei';

const nvPayment: NVPaymentCheckout = {
  sessionToken: 'YOUR_SESSION_TOKEN',
  merchantId: 'YOUR_MERCHANT_ID',
  merchantSiteId: 'YOUR_MERCHANT_SITE_ID',
  amount: '10.00',
  currency: 'USD',
};
```

`NVPaymentCheckout` has the following structure:

```ts
type NVPaymentCheckout = {
  sessionToken: string;
  merchantId: string;
  merchantSiteId: string;
  amount: string;
  currency: string;
  clientRequestId?: string;
  googlePayGateway?: string;
  googlePayGatewayMerchantId?: string;
  googlePayMerchantId?: string;
  googlePayMerchantName?: string;
  requestTimeout?: number;
  timeout?: number;
  userTokenId?: string;
  webMasterId?: string;
  sourceApplication?: SourceApplication;
  relatedTransactionId?: string;
  clientUniqueId?: string;
  customData?: string;
  billingAddress?: {
    addressMatch?: string;
    city?: string;
    country?: string;
    address?: string;
    addressLine2?: string;
    addressLine3?: string;
    zip?: string;
    state?: string;
    email?: string;
    phone?: string;
    cell?: string;
    firstName?: string;
    lastName?: string;
    county?: string;
    homePhone?: string;
    workPhone?: string;
  };
  shippingAddress?: {
    addressMatch?: string;
    city?: string;
    country?: string;
    address?: string;
    zip?: string;
    state?: string;
    email?: string;
    phone?: string;
    cell?: string;
    firstName?: string;
    lastName?: string;
    shippingCounty?: string;
    shipAddressLine2?: string;
    shipAddressLine3?: string;
  };
  userDetails?: {
    firstName?: string;
    lastName?: string;
    address?: string;
    zip?: string;
    state?: string;
    email?: string;
    phone?: string;
    city?: string;
    country?: string;
    county?: string;
  };
  merchantDetails?: {
    customField1?: string;
    customField2?: string;
    customField3?: string;
    customField4?: string;
    customField5?: string;
    customField6?: string;
    customField7?: string;
    customField8?: string;
    customField9?: string;
    customField10?: string;
    customField11?: string;
    customField12?: string;
    customField13?: string;
    customField14?: string;
    customField15?: string;
  };
  dynamicDescriptor?: {
    merchantName?: string;
    merchantPhone?: string;
    merchantEmail?: string;
    merchantCountry?: string;
  };
  addendums?: {
    localPayment?: {
      nationalId?: string;
      installmentType?: string;
      numberOfInstallments?: string;
    };
  };
};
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
    {
      onPaymentFormChange: (payload) => console.log('Field change:', payload),
      onFormValidated: (payload) => console.log('Form valid:', payload.isFormValid),
    },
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

- nvPayment: NVPaymentWallet
- countryCode: string
- onSuccess: function that triggers when the payment is successful
- onError: function that triggers when there is an error

**nvPayment** – an object of type `NVPaymentWallet`. Only `sessionToken`, `merchantId`, `merchantSiteId`, `amount` and `currency` are required. Example:

```tsx
import { type NVPaymentWallet } from 'react-native-nuvei';

const nvPayment: NVPaymentWallet = {
  sessionToken: 'YOUR_SESSION_TOKEN',
  merchantId: 'YOUR_MERCHANT_ID',
  merchantSiteId: 'YOUR_MERCHANT_SITE_ID',
  amount: '10.00',
  currency: 'USD',
};
```

`NVPaymentWallet` has the following structure:

```ts
type NVPaymentWallet = {
  sessionToken: string;
  merchantId: string;
  merchantSiteId: string;
  amount: string;
  currency: string;
  clientRequestId?: string;
  googlePayGateway?: string;
  googlePayGatewayMerchantId?: string;
  googlePayMerchantId?: string;
  googlePayMerchantName?: string;
  requestTimeout?: number;
  timeout?: number;
  userTokenId?: string;
  webMasterId?: string;
  sourceApplication?: SourceApplication;
  relatedTransactionId?: string;
  clientUniqueId?: string;
  customData?: string;
  billingAddress?: {
    addressMatch?: string;
    city?: string;
    country?: string;
    address?: string;
    addressLine2?: string;
    addressLine3?: string;
    zip?: string;
    state?: string;
    email?: string;
    phone?: string;
    cell?: string;
    firstName?: string;
    lastName?: string;
    county?: string;
    homePhone?: string;
    workPhone?: string;
  };
  shippingAddress?: {
    addressMatch?: string;
    city?: string;
    country?: string;
    address?: string;
    zip?: string;
    state?: string;
    email?: string;
    phone?: string;
    cell?: string;
    firstName?: string;
    lastName?: string;
    shippingCounty?: string;
    shipAddressLine2?: string;
    shipAddressLine3?: string;
  };
  userDetails?: {
    firstName?: string;
    lastName?: string;
    address?: string;
    zip?: string;
    state?: string;
    email?: string;
    phone?: string;
    city?: string;
    country?: string;
    county?: string;
  };
  merchantDetails?: {
    customField1?: string;
    customField2?: string;
    customField3?: string;
    customField4?: string;
    customField5?: string;
    customField6?: string;
    customField7?: string;
    customField8?: string;
    customField9?: string;
    customField10?: string;
    customField11?: string;
    customField12?: string;
    customField13?: string;
    customField14?: string;
    customField15?: string;
  };
  dynamicDescriptor?: {
    merchantName?: string;
    merchantPhone?: string;
    merchantEmail?: string;
    merchantCountry?: string;
  };
  addendums?: {
    localPayment?: {
      nationalId?: string;
      installmentType?: string;
      numberOfInstallments?: string;
    };
  };
};
```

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

- nvPayment: NVPaymentWallet
- countryCode: string
- onSuccess: function that triggers when the payment is successful
- onError: function that triggers when there is an error
- applePayMerchantId: string

**nvPayment** – an object of type `NVPaymentWallet`. Only `sessionToken`, `merchantId`, `merchantSiteId`, `amount` and `currency` are required. Example:

```tsx
import { type NVPaymentWallet } from 'react-native-nuvei';

const nvPayment: NVPaymentWallet = {
  sessionToken: 'YOUR_SESSION_TOKEN',
  merchantId: 'YOUR_MERCHANT_ID',
  merchantSiteId: 'YOUR_MERCHANT_SITE_ID',
  amount: '10.00',
  currency: 'USD',
};
```

`NVPaymentWallet` is the same type used by Google Pay above (see its structure there).

## Additional hooks

### useGetCardDetails

Returns a memoized async function that retrieves card details for either:

- A card entered through Nuvei Fields (`ModuleType.FIELDS`)
- A selected saved card or card payment method from Simply Connect

The hook validates the required merchant settings, selected card information, and card number before calling the card details API.

---

## Import

```ts
import { useGetCardDetails } from './hooks/useGetCardDetails';
```

---

## Signature

```ts
const getCardDetails = useGetCardDetails(moduleType);
```

### Parameters

| Name | Type | Description |
|--------|------|-------------|
| `moduleType` | `ModuleType` | Determines where card information is retrieved from. |

### Returns

A memoized async function:

```ts
() => Promise<GetCardDetailsResponse>
```

---

## Behavior

### When `moduleType === ModuleType.FIELDS`

The hook retrieves:

- Card number from Nuvei Fields
- Merchant configuration from `transactionDetails`

The following payload is sent:

```ts
{
  cardNumber,
  merchantId,
  merchantSiteId,
  sessionToken
}
```

---

### When using Simply Connect

The hook retrieves:

- Merchant configuration from `nvPaymentMerchantSettings`
- Selected payment method from `SimplyConnectContext`

Supported card types:

- `PaymentCardTypes.SELECT_METHOD`
- `PaymentCardTypes.MY_METHOD`

#### SELECT_METHOD

Uses the selected card number:

```ts
{
  cardNumber,
  merchantId,
  merchantSiteId,
  sessionToken
}
```

#### MY_METHOD

Uses the saved payment option identifier:

```ts
{
  userPaymentOptionId,
  merchantId,
  merchantSiteId,
  sessionToken
}
```

---

## Validation

The hook performs several validations before calling the API.

### Get Card Details Disabled

If `getCardDetailsEnabled` is `false`:

```ts
{
  status: ResponseStatuses.ERROR,
  errCode: ERROR_CODES.INTERNAL_ERROR,
  reason: 'Get card details is not enabled.'
}
```

---

### Missing Card Information

If neither a card number nor a user payment option ID can be determined:

```ts
{
  status: ResponseStatuses.ERROR,
  errCode: ERROR_CODES.INTERNAL_ERROR,
  reason: 'Card details not found.'
}
```

---

### Invalid Card Number

If the card number fails validation through `getParsedCard()`:

```ts
{
  status: ResponseStatuses.ERROR,
  errCode: ERROR_CODES.INTERNAL_ERROR,
  reason: 'Card number is not valid.'
}
```

---

## Exceptions

The hook throws an error when required merchant settings are unavailable.

### Missing transaction details

```ts
throw new Error('Merchant settings not found.');
```

Occurs when:

```ts
moduleType === ModuleType.FIELDS
```

and `transactionDetails` is missing (you pass ModuleType.FIELDS value to the hook in Simply connect).

---

### Missing merchant settings

```ts
throw new Error('Merchant settings not found.');
```

Occurs when:

```ts
moduleType === ModuleType.CHECKOUT
```

and `nvPaymentMerchantSettings` is missing (you pass ModuleType.FIELDS value to the hook in NuveiFields).

---

### Invalid Payment Method

```ts
throw new Error('The selected method is not a card.');
```

Occurs when the currently selected payment method is not a supported card type.

---

## Network Errors

Any API failure is converted into:

```ts
{
  status: ResponseStatuses.ERROR,
  errCode: ERROR_CODES.INTERNAL_ERROR,
  reason: error.message || 'Network failure or timeout'
}
```

---

## Example

```tsx
const getCardDetails = useGetCardDetails(ModuleType.FIELDS);

const handleCardValidation = async () => {
  const response = await getCardDetails();

  if (response.status === ResponseStatuses.ERROR) {
    console.error(response.reason);
    return;
  }

  console.log(response);
};
```

---

## Dependencies

The returned callback is memoized using:

```ts
[
  moduleType,
  nvPaymentMerchantSettings,
  card.number,
  selectedCardRef,
  selectedCardValuesRef
]
```

The callback reference changes only when one of these dependencies changes.

---

### useAuthenticate3d

A hook that returns a function to initiate a direct payment/authentication using 3D Secure. Use this hook for payments without using the UI components.

#### Import

```ts
import { useAuthenticate3d } from 'react-native-nuvei';
```

#### Signature

```ts
const authenticate3d = useAuthenticate3d();
```

#### Parameters of the returned function

The hook returns a function with the following signature:
```ts
(
  nvPayment: NVPaymentBody,
  forceWebChallenge: boolean,
  onSuccess: (res: any) => void,
  onError: (error: any) => void
) => Promise<any>
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `nvPayment` | `NVPaymentBody` | The transaction configuration and payment method options. |
| `forceWebChallenge` | `boolean` | Determines if the 3D Secure web challenge should be forced. |
| `onSuccess` | `(res: any) => void` | Callback function executed on successful payment/authentication. |
| `onError` | `(error: any) => void` | Callback function executed on payment/authentication failure or error. |

#### Behavior

1. Initializes the 3D Secure authentication flow by invoking `initPayment` under the hood.
2. Checks for errors using `auth3dErrorHandler`. If an error occurs, it calls `onError`.
3. Performs client payment processing (`clientPayment`). If it detects an error, it calls `onError`.
4. If the payment is successful and approved, it calls `onSuccess`.
5. If a web challenge is required (e.g. for 3D Secure verification), it opens the web challenge in a web view automatically.

### useCreatePayment

A hook that returns a function for creating a direct payment, including 3D Secure authentication when required. Use this hook to process payments without using the UI components.

#### Import

```ts
import { useCreatePayment } from 'react-native-nuvei';
```

#### Signature

```ts
const createPayment = useCreatePayment();
```

#### Parameters of the returned function

The hook returns a function with the following signature:

```ts
(
  nvPayment: NVPaymentBody,
  forceWebChallenge: boolean,
  onSuccess: (res: any) => void,
  onError: (error: any) => void
) => Promise<any>
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `nvPayment` | `NVPaymentBody` | The transaction configuration and payment method options. |
| `forceWebChallenge` | `boolean` | Determines whether the 3D Secure web challenge should be forced. Defaults to `false`. |
| `onSuccess` | `(res: any) => void` | Callback function executed when the payment is approved. |
| `onError` | `(error: any) => void` | Callback function executed when the payment is declined or an error occurs. |

#### Behavior

1. Initializes the payment and 3D Secure flow using the supplied payment option and merchant settings.
2. Validates the initialization response and calls `onError` if an error occurs.
3. Creates the payment through the client payment endpoint.
4. Calls `onSuccess` when the payment is approved, or `onError` when it is declined or fails.
5. If a 3D Secure web challenge is required, opens it in a web view automatically and calls `onSuccess` after successful completion.
