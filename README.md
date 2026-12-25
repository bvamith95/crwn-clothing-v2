# CRWN Clothing

An online clothing store with sign-in, a cart and test checkout. This is the capstone project of the Zero To Mastery course "Complete React Developer" (Andrei Neagoie and Yihua Zhang), which I took on Udemy in 2023. I built it by following the course, section by section.

## What it does

- Browse products by category
- Sign up and sign in with email or Google (Firebase Authentication)
- Add to cart, change quantities, and check out
- Pay with Stripe in test mode, through a Netlify serverless function
- Installable as a progressive web app

## How it's built

React and TypeScript, Redux with redux-saga for state, styled-components for styling, Firebase (Firestore) for product and user data, Stripe for payments.

The commit history follows the course: React context first, then a move to Redux, then sagas, then the conversion to TypeScript, then performance work and the PWA.

## Related repos

- [crwn-clothing](https://github.com/bvamith95/crwn-clothing): my first pass at the same project in 2021, with class components
