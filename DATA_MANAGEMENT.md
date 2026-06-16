# Data Management & Analytics

Tips for managing and understanding your school van service data.

## Viewing Student Records

### Student Detail Page

Each student has a comprehensive profile showing:
- **Personal Info**: Name, age, school, batch
- **Location & Times**: Pickup address, pickup time, drop time
- **Parent Contact**: Name, relation, phone numbers (tap to call)
- **Fee Status**: Monthly/yearly fee, total paid, pending amount, progress bar
- **Payment History**: Complete list of all payments with dates and methods

### How to View

1. Go to **Students** page
2. Click any student card to see full details
3. Scroll down to see payment history
4. Click "View Details" on Fee page also takes you here

## Recording Payments

### Payment Methods Supported

- 💵 **Cash**: Hand-to-hand payment
- 📱 **UPI**: Digital transfer (e.g., Google Pay, PhonePe)
- 🏦 **Cheque**: Check payment (record the check number)
- 🏦 **Bank Transfer**: Direct bank deposit

### Recording a Payment

1. Go to student's detail page
2. Scroll to **"Fee Summary"** section
3. Click **"Record Payment"**
4. Fill in:
   - **Amount**: Any value (e.g., ₹3500 for 3 months, or advance)
   - **Method**: Select from dropdown
   - **Date**: Defaults to today (change if needed)
   - **Note** (optional): "Cheque #4521", "Advance for 3 months", etc.
5. Click **"Record Payment"**
6. Payment appears in history instantly

### Payment Examples

| Scenario | Amount | Note |
|----------|--------|------|
| Regular monthly | 1200 | Empty (or "January payment") |
| 3-month advance | 3600 | "Advance for Apr-Jun" |
| Partial payment | 500 | "₹500 of ₹1200" |
| Cheque deposit | 2400 | "Cheque #1234 (Feb-Mar)" |
| Round-off payment | 3500 | "Round-off for 3 months" |
| Refund | -500 | "Refund for early withdrawal" |

## Fee Tracking & Calculations

### How Yearly Fee is Calculated

```
Yearly Fee = Monthly Fee × 12

Example:
- Monthly Fee: ₹1,200
- Yearly Fee: ₹1,200 × 12 = ₹14,400
```

### How Pending Amount is Calculated

```
Pending = Yearly Fee - Total Paid

Example:
- Yearly Fee: ₹14,400
- Total Paid: ₹10,000
- Pending: ₹14,400 - ₹10,000 = ₹4,400

If Total Paid > Yearly Fee:
- Student has "Advance" or "Overpaid"
- Amount: ₹10,000 - ₹14,400 = -₹(4,400) Advance
```

### Fee Overview Filters

On the **Fee Overview** page, filter by:

- **All Students**: Show everyone
- **Has Pending Dues**: Show students with pending amounts (₹1 or more)
- **Fully Paid**: Show students with ₹0 pending
- **Advance / Overpaid**: Show students who have paid MORE than yearly fee

## Batch Management

Batches help organize students by:
- School
- Pickup time
- Drop-off time

### Creating a Batch

1. Go to **Batches** page
2. Click **"Add Batch"**
3. Fill in:
   - **Batch Label**: e.g., "DPS Morning", "St. Mary's Evening"
   - **School**: Which school (auto-suggests existing schools)
   - **Pickup Time**: When do you pick up?
   - **Drop Time**: When do students get dropped?
4. Click **"Add Batch"**

### Assigning Students to Batches

1. When adding a student, select **Batch / Section**
2. Student automatically appears in that batch's count
3. Edit student to change batch

### Why Use Batches?

- 📋 Organize students logically
- 🕐 Plan routes by timing
- 📊 See student count per batch
- 🚐 Manage multiple van routes separately

## Managing Schools

Schools are managed automatically:

1. **First Time**: Schools are created when you add the first student from that school
2. **Reuse**: Subsequent students can select existing schools
3. **View Schools**: See all schools when adding/editing students

### Adding a New School

Schools can be added:
- When adding a new student (dropdown)
- Via Schools management (future feature)

## Monthly Fee Review Checklist

Do this once a month to stay on top of payments:

### Week 1 of Next Month

```
□ Open Fee Overview
□ Filter by "Has Pending Dues"
□ Note students with large pending amounts
□ Send reminders to parents (external, not in app)
```

### Payment Recording

```
□ Collect payments from parents/guardians
□ Record each payment in app (amount, method, date)
□ Add notes (e.g., "received cheque", "UPI confirmed")
□ Verify pending amounts updated
```

### Month-End Report

```
□ Go to Fee Overview
□ Note total expected (yearly) vs collected
□ Calculate % coverage: (Total Paid / Total Expected) × 100
□ Identify which students owe most
□ Plan follow-ups for next month
```

## Data Export Ideas

Currently the app doesn't support export, but you can:

1. **Take Screenshots**: Use Print Screen (Ctrl+PrtScn) of Fee Overview
2. **Print**: Ctrl+P from any page for PDF printout
3. **Manual Copy**: Manually copy data to Excel if needed

## Data Backups

**Good news**: Firestore automatically backs up all data!

- ✅ Automatic daily backups to Google Cloud
- ✅ Recoverable for 35 days if anything is deleted
- ✅ No action needed from you

If you accidentally delete a record:
1. Contact Firebase support immediately
2. They can restore from a specific backup point

## Real-Time Sync Examples

All changes sync instantly across devices:

### Example 1: Recording Payment on Phone
```
1. Dad records payment on phone: ₹3000
2. Instantly, Mom sees:
   - Student's pending updated
   - Total collected updated
   - Payment appears in history
3. No refresh needed
```

### Example 2: Adding Student on Tablet
```
1. Mom adds a new student via tablet
2. Dad's phone instantly shows:
   - New student in list
   - Updated student count on dashboard
3. Dad can edit the student without conflicts
```

### Example 3: Multiple Devices, One Profile
```
1. Dad's phone shows "Student: John, Pending: ₹5000"
2. Mom records payment on laptop for John: ₹5000
3. Dad's phone INSTANTLY updates to "Student: John, Pending: ₹0"
4. No need to refresh - Firestore listeners handle it
```

## Troubleshooting Data Issues

### Payment Not Showing

1. Refresh the page (F5)
2. Check browser network tab (F12) for errors
3. Verify you're viewing the right profile (Mom vs Dad)

### Pending Amount Not Updating

1. Wait 2 seconds (real-time takes a moment)
2. Refresh the page
3. Check payment was actually recorded (scroll payment history)

### Student Disappeared

1. Confirm they weren't deleted by accident
2. Check you're viewing the right profile
3. Try searching by name on Students page

### Fee Numbers Seem Wrong

1. Check Monthly Fee amount is correct
2. Count all payments in history
3. Do the math: Yearly = Monthly × 12, Pending = Yearly - Paid

## Tips for Accurate Tracking

1. **Record Immediately**: Record payments as they're received
2. **Use Descriptive Notes**: "Cheque #1234, Mar payment" helps tracking
3. **Round-off Payments**: It's ok to accept ₹3500 for 3 months instead of exact ₹3600
4. **Verify Yearly Fee**: Double-check monthly fee amount for each student
5. **Phone Number Format**: Store as "+91 9876543210" for consistency

## FAQ

**Q: Can I edit a payment after recording?**
A: Delete it and record again with the correct amount.

**Q: What if a cheque bounces?**
A: Delete the payment from history, add a note next time recording actual payment.

**Q: Can I change a student's monthly fee?**
A: Yes, edit the student. New yearly fee = new monthly × 12. Old payments are not recalculated (correct behavior).

**Q: Do you support partial payments?**
A: Yes! Record any amount. Pending = Yearly - Total Paid.

**Q: Can Mom and Dad see each other's students?**
A: No. Each profile only sees their own students (complete separation).

**Q: Is my data private?**
A: Yes. Only the account owner (Mom & Dad's shared login) can see the data. Firestore rules enforce this.

---

**Questions?** See README.md or FIREBASE_SETUP.md
