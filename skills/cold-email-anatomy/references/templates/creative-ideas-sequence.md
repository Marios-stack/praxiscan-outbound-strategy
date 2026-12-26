# Creative Ideas, 3-email sequence

Use for: a Creative Ideas Campaign to one industry. For content offers the ideas come from `content-angles`.
Fill once per campaign, same for every lead: `[PROOF LINE]` (one real result), `[ΘΕΜΑ]` (the relevant element, e.g. το content σας), `[ΚΛΑΔΟΣ]` (the industry, in the right case), `[LEAD MAGNET]` (what email 2 offers), `[ΟΦΕΛΟΣ]` (what the lead magnet lets them do). Bracketed text is not a merge field: replace it before upload.
Variables: {{firstName}} (vocative), {{companyArticle}}, {{idea1}}, {{idea2}}, {{idea3}}. Ideas shown as "• " bullets (campaigns are text-only).
Timing: email 2 three days after email 1, email 3 four days after email 2; emails 2 and 3 in the same thread.

## Email 1 (subject: {{RANDOM | 3 ιδέες | ιδέες}})
{{RANDOM | Καλησπέρα | Γεια σου | Καλημέρα }} {{firstName}},

[PROOF LINE]

{{RANDOM | Έκανα μία ανάλυση | Έκανα μια σύντομη ανάλυση}} για {{companyArticle}} και [ΘΕΜΑ] και {{RANDOM | σκέφτηκα | κατέληξα σε}} 3 ιδέες που {{RANDOM | μπορείτε να εφαρμόσετε | θα μπορούσατε να εφαρμόσετε}}:

• {{idea1}}
• {{idea2}}
• {{idea3}}

{{RANDOM | Εάν μπορούσαμε να σας βοηθήσουμε να τις εφαρμόσετε, θα σας ήταν χρήσιμο αυτό; | Αν μπορούσαμε να σας βοηθήσουμε να τις εφαρμόσετε, θα σας ήταν χρήσιμο; | Θα σας ήταν χρήσιμο αν σας βοηθούσαμε να τις εφαρμόσετε;}}

## Email 2 (lead magnet, no social proof repeated)
{{RANDOM | Καλησπέρα | Γεια σου | Καλημέρα}} {{firstName}},

{{RANDOM | Ήθελα να προσθέσω πως | Επανέρχομαι γιατί ήθελα να αναφέρω πως | Ήθελα να επανέλθω και να αναφέρω πως}}, {{RANDOM | με βάση την εμπειρία μας | μέσα από τη δουλειά μας}} [ΚΛΑΔΟΣ, π.χ. στον τουρισμό], {{RANDOM | έχουμε δημιουργήσει | έχουμε διαμορφώσει}} [LEAD MAGNET], [ΟΦΕΛΟΣ].

{{RANDOM | Θα θέλατε να σας το στείλω; | Να σας το στείλω; | Θα σας ήταν χρήσιμο να σας το στείλω;}}

## Email 3 (routing)
{{RANDOM | Καλησπέρα | Γεια σου | Καλημέρα}} {{firstName}},

{{RANDOM | Κανένα πρόβλημα αν αυτό δεν είναι προτεραιότητα αυτή τη στιγμή. | Καταλαβαίνω αν αυτό δεν είναι στις άμεσες προτεραιότητές σας. | Αν αυτό δεν είναι προτεραιότητα για εσάς αυτή την περίοδο, κανένα πρόβλημα.}}

{{RANDOM | Αν το χειρίζεται κάποιο άλλο άτομο στην ομάδα, | Αν υπάρχει άλλος υπεύθυνος για αυτό, | Αν ανήκει σε κάποιον συνάδελφο,}} {{RANDOM | θα μπορούσατε να μου πείτε με ποιον να μιλήσω για τις ιδέες; | ποιος θα ήταν ο καλύτερος άνθρωπος για να συζητήσουμε τις ιδέες;}}

## Notes
- This is a skeleton: before upload, add blocks until it meets the spintax minimum in `campaign-builder` section 3.
