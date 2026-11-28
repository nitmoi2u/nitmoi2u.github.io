# delivery analyzer
**by nitmoi** · necessity is the mother of invention

**Status:** v1 built
**Category:** Earnings & shift tracking
**Privacy:** All data stored locally in the browser, never uploaded, never shared

---

## Origin
Built originally in Android Studio by the founder out of personal necessity as an independent takeaway delivery driver. Rebuilt as a privacy-first browser tool under the nitmoi brand.

---

## What it does

### Core logic (v1)
- Inputs per delivery: order cost (includes your delivery charge), cash or card (explicit toggle, default cash), cash received (cash jobs) or card tip (card jobs), your delivery charge
- Cash job: you owe the restaurant order cost minus your charge. Anything the customer paid above the order cost is your tip. If they paid less, the app warns you and shows how much you are out of pocket.
- Card job: the customer paid the restaurant's card machine, including any card tip, so the restaurant owes you your charge plus the card tip
- Checks: no negative amounts, order cost above 0, charge no more than the order cost (a charge of 0 is fine)
- Tip amount and tip percentage with positive reinforcement labels (the label uses the same rounded % shown on screen)
  - 15%+ = "generous tip!"
  - 8% to under 15% = "solid tip"
  - Below 8% = "standard tip" (never negative)

### Shift analytics
- Running delivery count
- Total tips, and average tip and tip rate across the deliveries that were tipped (untipped jobs are left out of the averages)
- Settlement for end of night: cash to hand back, what the restaurant owes you on card jobs (charges plus card tips), and the net figure
- Remove a wrongly logged delivery; end shift asks before saving

### History
- Each shift saved with date, delivery count, earnings, tips and the same net settlement shown on the shift screen
- Shifts saved by versions before this fix only counted cash jobs in the settlement; they are labelled as such
- Delete a single shift
- All-time stats: total shifts, all-time tips, best shift, average per shift

### Data portability
- Export full history as timestamped JSON backup
- Import JSON on any device: merges, skips shifts already there, and rejects a damaged or wrong file without changing anything
- Designed for new device setup without losing history
- "delete all my delivery data" on the data tab (only this tool's data)

---

## Files
- `delivery-analyzer.html`: single file, self-contained, no dependencies, makes no network requests

---

## Branding applied
- nitmoi wordmark with tool name in header (links to the homepage), tagline in footer
- Core blue (#185FA5) primary colour
- Privacy badge: "your data never leaves your device"
- Lowercase tool name throughout

---

## TODO before launch
- [ ] Test on Android and iOS browsers
- [ ] Test JSON export/import on mobile
- [ ] Write Gumroad listing copy
- [ ] Write Reddit launch post

---

## v2 Roadmap
- Receipt / summary screenshot scanning to auto-populate entries
- In-app navigation to delivery address
- Multi-platform comparison (Uber Eats, Just Eat, Deliveroo alongside independent)
- Hourly rate calculation (add shift start/end time)
- Weekly and monthly earnings charts
