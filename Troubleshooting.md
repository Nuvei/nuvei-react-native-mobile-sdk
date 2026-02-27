# React Native Mobile SDK -- Troubleshooting Guide (for Merchants)

This guide helps merchants diagnose and resolve common integration and
payment flow issues when using the React Native Mobile SDK.

------------------------------------------------------------------------

# 1. Installation & Setup Issues

## Apple Pay / Google Pay buttons do not appear

### Possible Causes

-   Native modules are not properly linked
-   Apple Pay merchant ID is not configured
-   Google Pay is not supported on the device
-   Order object is null or missing required fields

### Resolution

-   Reinstall dependencies:

        rm -rf node_modules
        npm install
        cd ios && pod install

-   Ensure Apple Pay is enabled in Xcode and a valid merchant ID is
    provided

-   Confirm Google Pay availability using canMakePayment()

-   Verify that a valid order object is passed to the SDK

------------------------------------------------------------------------

# 2. initPayment Errors (Nuvei Fields)

## Backend rejects InitPayment request

### Possible Causes

-   Missing sessionToken
-   Missing amount or currency
-   Invalid merchantId or merchantSiteId
-   Incorrect sourceApplication

### Resolution

-   Verify that order contains:
    -   amount
    -   currency
    -   sessionToken
    -   merchantId
    -   merchantSiteId
-   Ensure sessionToken is not expired
-   Confirm correct environment (test vs production)

------------------------------------------------------------------------

# 3. Card Validation Errors

## Invalid Card Number

### Possible Causes

-   Unsupported card brand
-   Incorrect card number format

### Resolution

-   Ensure the card number is entered in full
-   Verify card brand restrictions
-   Check card formatting (#### \#### \#### ####)

------------------------------------------------------------------------

## Invalid Expiry Date

### Possible Causes

-   Expiry date is in the past
-   Incorrect MM/YY format

### Resolution

-   Confirm expiry format is MM/YY
-   Ensure expiration month is between 01 and 12
-   Validate card is not expired

------------------------------------------------------------------------

## Invalid CVV

### Possible Causes

-   CVV length does not match card type

### Resolution

-   Visa/Mastercard: 3 digits
-   Amex: 4 digits

------------------------------------------------------------------------

# 4. 3D Secure (3DS) Issues

## 3DS Challenge Not Opening

### Possible Causes

-   WebView not installed or linked
-   Device network issues
-   Backend 3DS initialization failure

### Resolution

-   Ensure react-native-webview is installed
-   Confirm internet connectivity
-   Inspect logs for auth3D or verify3d failures

------------------------------------------------------------------------

## 3DS Flow Not Returning Result

### Possible Causes

-   WebView interrupted
-   Challenge cancelled by user
-   Backend verify3d failure

### Resolution

-   Ensure WebView remains mounted
-   Check backend logs for verify3d response
-   Confirm proper callbacks are implemented

------------------------------------------------------------------------

# 5. Apple Pay Issues

## Apple Pay Sheet Does Not Open

### Possible Causes

-   Apple Pay not supported on device
-   Merchant ID not configured
-   Invalid payment configuration

### Resolution

-   Test on real iOS device
-   Verify applePayMerchantId
-   Confirm order contains valid amount and currency

------------------------------------------------------------------------

## Apple Pay Transaction Declined

### Possible Causes

-   Backend rejection
-   Invalid token

### Resolution

-   Inspect clientPaymentIosAndroid response
-   Verify backend Apple Pay configuration

------------------------------------------------------------------------

# 6. Google Pay Issues

## Google Pay Not Available

### Possible Causes

-   Device does not support Google Pay
-   Google Pay not configured in Play Services

### Resolution

-   Test on supported Android device
-   Verify Google Pay environment configuration

------------------------------------------------------------------------

# 7. Saved Payment Methods Issues

## savePm Not Working

### Possible Causes

-   savePm not included in paymentSettings
-   userPaymentOptionId misconfigured

### Resolution

-   Ensure savePm is set correctly in paymentSettings
-   Confirm userTokenId is provided

------------------------------------------------------------------------

## deletePaymentMethod Fails

### Possible Causes

-   Invalid payment option ID
-   Backend rejection

### Resolution

-   Verify payment option ID exists
-   Check backend deletePaymentMethod response

------------------------------------------------------------------------

# 8. Common Backend Errors

## Payment Declined

### Possible Causes

-   Insufficient funds
-   Fraud rules triggered
-   Incorrect payment data

### Resolution

-   Inspect backend response status
-   Review ERROR_CODES returned by API

------------------------------------------------------------------------

## Session Expired

### Possible Causes

-   sessionToken timeout exceeded

### Resolution

-   Request a new sessionToken before retrying payment

------------------------------------------------------------------------

# 9. Debugging Recommendations

-   Log InitPaymentBody before sending request
-   Log tokenize and 3DS responses
-   Monitor WebView console output
-   Validate environment configuration (test vs production)
-   Enable backend logging for Auth3D and Payment requests

------------------------------------------------------------------------

For persistent issues, provide logs including: - InitPayment payload -
3DS response - clientPayment response - Device type and OS version
