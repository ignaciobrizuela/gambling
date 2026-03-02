# User Flows

## 1. User: Placing a Bet
1.  **Login**: User logs into the internal web app.
2.  **View Races**: User navigates to the dashboard and sees "Today's Race".
3.  **Select Horse**: User views the list of horses and their odds.
4.  **Enter Stake**: User enters the amount of credits they want to bet.
5.  **Confirm**: User clicks "Place Bet". The system deducts credits and confirms the bet.

## 2. Admin: Creating Races
1.  **Admin Login**: Admin enters the administrative area.
2.  **Schedule Race**: Admin provides race name, date, and time.
3.  **Add Horses**: Admin adds horses to the race and assigns odds multipliers (e.g., 2.0, 5.0).
4.  **Publish**: Race becomes visible to users for betting.

## 3. Admin: Settling a Race
1.  **Select Race**: Admin selects a race that has finished.
2.  **Select Winner**: Admin picks the winning horse from the list.
3.  **Settle**: Admin clicks "Settle Race".
4.  **Point Allocation**: The system identifies all users who bet on the winner and adds `(bet_amount * odds)` points to their account.

## 4. User: Redeeming a Reward
1.  **View Rewards**: User navigates to the "Rewards Shop".
2.  **Choose Reward**: User selects a reward (e.g., "Presentation Immunity").
3.  **Redeem**: User clicks "Redeem".
4.  **Validation**: System checks if user has enough points.
5.  **Confirmation**: Points are deducted, and the redemption is logged for HR/Admin visibility.
