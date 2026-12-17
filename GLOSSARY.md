# Course Platform

Learners buy courses and work through their lessons. This glossary fixes the words we use for those things, in code, copy and conversation.

## Language

### Purchases

**Purchase**:
One **Buyer** paying for a course, either for themselves or for a set of **Seats**.
_Avoid_: Order, transaction

**Buyer**:
The person who paid for a **Purchase**.
_Avoid_: Customer, purchaser

**Learner**:
A person enrolled in a course, whether they made the **Purchase** themselves or **claimed** a **Seat**.
_Avoid_: Student, user

**Admin**:
A person who runs the platform itself, and the only one who decides a **Refund request**.
_Avoid_: Administrator, staff, team admin

**Team manager**:
The person who hands out the **Seats** of a **Team purchase**, usually its **Buyer**.
_Avoid_: Team admin, team owner

**Team purchase**:
A **Purchase** of several **Seats**, which the **Buyer** hands out and does not use themselves.
_Avoid_: Team licence, bulk purchase

**Seat**:
One place in a **Team purchase**, which a **Learner** can **claim** to be enrolled.
_Avoid_: Coupon, licence, code

**Claim**:
A **Learner** taking a **Seat**, after which the **Seat** belongs to them and can't be handed back.
_Avoid_: Redeem

### Refunds

**Refund request**:
A **Buyer**'s ask to get their money back for a **Purchase**, which waits on an **Admin**'s decision and ends **Approved** or **Declined**.
_Avoid_: Cancellation, Reversal, Chargeback, refund (for the ask itself)

**Requested**:
The state of a **Refund request** that is waiting on a decision.
_Avoid_: Open, pending, raised

**Approved**:
The state of a **Refund request** that was granted, which makes a **Refund**.
_Avoid_: Accepted, granted

**Declined**:
The state of a **Refund request** that was turned down; nothing is given back, and the decision is final for that **Purchase**.
_Avoid_: Rejected, denied

**Reason**:
The **Buyer**'s own explanation, sent with a **Refund request**, of why they want their money back.
_Avoid_: Note, comment

**Refund**:
Money going back to the **Buyer** for an **Approved** **Refund request**; the **Purchase** is undone with it and its access ends.
_Avoid_: Cancellation, Reversal, chargeback

**Refund amount**:
What the **Buyer** actually paid for the **Purchase** (for a **Team purchase**, the whole of it), which is what a **Refund** gives back.
_Avoid_: List price, course price

**Refund window**:
The 14 days after a **Purchase** during which a **Refund request** can be made.
_Avoid_: Cancel window

**Refund eligibility**:
Whether a **Purchase** can still have a **Refund request** made: inside the **Refund window**, under 2 hours watched, under half the lessons completed, no earlier **Refund request** on it **Declined**, and for a **Team purchase**, no **Seat** yet **claimed**.
_Avoid_: Cancellable, refundable (as loose adjectives)

**Chargeback**:
A dispute the cardholder raises with their bank, outside the platform; never a **Refund request**.
