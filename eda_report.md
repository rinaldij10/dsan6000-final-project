This file is to document some information on my thoughts and updates looking at exploratory data analysis on the FHIR synthetic healthcare records database.
I am working by myself on this project for DSAN6000

I started by taking a look at the medication requests file. This file contains events that go back all the way to the 1950s. It looks like the number of events has started to trend upward since the start of the 2010s, as the annual average started going from roughly 50 to more than double that number.

I then looked at the conditions that were leading to the most medical requests. Hypertension was by far the most, with over 70% of all of the events in the medication request file. Asthma and diabetes also have a good percentage of events, but nowhere near that of hypertension. 

I also wanted to look at the percentage of medication requests that were successfully administered to patients. However, after joining the ID columns of the two json tables, there were no matching values, so I think there is an issue there. 

I looked at the percentage of patients that had procedures done, and I performed this by merging the two datasets together on the patient ID. To my surprise, all 109 patients have undergone a procedure, which makes me think there is some issue with this dataset, or with the way a procedure is defined. 

I looked at the number of procedures conducted over time, and it looks like the jump in medication requests is also backed up by a similar jump in medical procedures among the same population of patients. 

Lastly, I wanted to know what kinds of medications/doses were the most common of all the medication requests. It looks like lisinopril is the most common, with amLODIPine falling closely behind. This makes sense, as both are common treatment methods for high blood pressure, which we determined earlier is the most common reason patients are receiving medical treatment requests. 