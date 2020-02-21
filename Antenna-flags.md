<h3>Flags found by Michael:</h3>

Caveat: This set of antenna flags might not be minimal. May also be out of date in 2017 - HG

Antenna numbers start from 1. I flag both polarizations for each antenna.

    Every eighth antenna   [I think "every eight" is no longer an issue - HG]
    73
    105
    126
    146
    149
    158
    162
    165
    169
    198
    225
    226
    247 through 256

Furthermore, if I attempt a polarization calibration I flag antennas 5+n*16 and 6+n*16.

For the 100 hour dataset we collected last year, I flag the following fiber antennas:

       121
       186
       187
       190
       239
       242

Note: The numbers here start from 1 and is the number of the core  antenna that
was replaced by this fiber antenna. Let me know if you need the mapping from
"number of replaced core antenna" to "true antenna number".

Some fibre antennas had their polarizations flipped. From Marin: "From the 100-hour run in March 2016, three expansion antennas had their polarizations swapped; these are (0-indexed) 120,185,186.
As of Jan 2017, this increased to 9 expansion antennas; these are (0-indexed) 120,125,185,186,187,188,191,242,243."  


<h3>cuwarp flags</h3>


The current set of flags used by cuwarp was found by looking for bad patterns in the auto-correlations for each stand (see https://github.com/ledatelescope/cuwarp/blob/master/memos/problem_data.pdf) and we also flag out the CalTech fibre-optic stands (see https://www.cfa.harvard.edu/twpub/LEDA/LEDAMemoSeries/arx_changes.pdf). The current set of bad stands, is (numbering from 0):

0
56
57
59
61
72
74
75
76
77
78
93
104
105
107
122
127
128
141
142
157
164
172
178
183
186
190
197
219
220
222
224
225
236
238
240
243
246
247
248
249
250
252
255

Therefore the fibre stands I am using for delay fitting are 58, 60, 62, 63, 120, 121, 123, 124, 125, 126, 184, 185, 187, 188, 189, 191, 239, 241, 242, 244, 245, i.e. those not flagged in the above list.

Some baselines are flagged because of cross talk. For stand N, we flag baselines that go from N+1 and N+2 to N. 

<h3>Delay fitting flags</h3>
During delay fitting, some fibre stands were rejected due to quality checks that look for a good phase ramp across the channels. The baselines that were <i>accepted</i> are: (n.b. LEDA stands are too numerous to list)
<pre>
63 58
120 58
120 60
121 58
121 60
121 62
123 58
123 62
123 63
123 120
124 58
124 60
124 62
125 62
125 63
125 120
125 121
126 58
126 62
126 63
126 121
126 123
184 58
184 60
184 62
184 63
184 121
184 123
184 124
184 125
184 126
185 60
185 120
185 121
185 125
187 60
187 62
187 120
187 123
187 125
188 60
188 120
188 123
188 125
188 126
188 184
188 185
189 58
189 60
189 62
189 63
189 123
189 125
189 126
191 58
191 120
191 121
191 124
191 125
191 126
191 185
191 187
239 60
239 62
239 63
239 121
239 123
239 124
239 125
239 126
239 184
239 191
241 58
241 60
241 62
241 124
241 125
241 126
241 188
241 189
241 191
242 62
242 120
242 123
242 125
242 185
242 187
242 188
242 191
242 239
244 58
244 60
244 62
244 63
244 123
244 124
244 125
244 126
244 184
244 189
244 191
244 239
245 62
245 63
245 121
245 123
245 125
245 126
245 184
245 189
245 191
245 241
</pre>