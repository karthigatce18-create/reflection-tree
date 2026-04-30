```mermaid
graph TD
  start([Start]) --> q1["Q1: Reaction when things didn't go as planned"]

  q1 --> d1{Axis 1 Decision}
  d1 --> r1_internal["Internal orientation"]
  d1 --> r1_external["External orientation"]

  r1_internal --> q2["Q2: Step in or let it slide"]
  r1_external --> q2

  q2 --> d2{Axis 1 Decision}
  d2 --> r2_internal["Ownership taken"]
  d2 --> r2_external["Stayed cautious"]

  r2_internal --> bridge1["Bridge → Contribution"]
  r2_external --> bridge1

  bridge1 --> q3["Q3: Output for the day"]

  q3 --> d3{Axis 2 Decision}
  d3 --> r3_contribution["High contribution"]
  d3 --> r3_entitlement["Minimum effort"]

  r3_contribution --> q4["Q4: Took unassigned work"]
  r3_entitlement --> q4

  q4 --> d4{Axis 2 Decision}
  d4 --> r4_contribution["Stepped up"]
  d4 --> r4_entitlement["Stayed within role"]

  r4_contribution --> bridge2["Bridge → Awareness"]
  r4_entitlement --> bridge2

  bridge2 --> q5["Q5: Focus in conversation"]

  q5 --> d5{Axis 3 Decision}
  d5 --> r5_others["Focused on others"]
  d5 --> r5_self["Focused on self"]

  r5_others --> q6["Q6: Noticed someone struggling"]
  r5_self --> q6

  q6 --> d6{Axis 3 Decision}
  d6 --> r6_others["Supported others"]
  d6 --> r6_self["Stayed self-focused"]

  r6_others --> summary["Summary"]
  r6_self --> summary

  summary --> end([End])
```
