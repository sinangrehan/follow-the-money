# AI Disclosure

## Code that AI wrote:
- example.json: I asked Claude to write mock data while I design the javascript and was working on extracting data (I'm currently using this for the website)
- checkbox markup and CSS: I had Claude write this for me because I couldn't finish it before the peer review meeting (originally it was a slider but I recoded it as two checkboxes)
- The reset button, particularly the html

## Problems AI helped me solve:
- Claude helped me figure out what the exact formatting needed to be for read_csv (specifically quote = "|")
- The encoding of one of the data files (indivs20.txt) raised an error (I assume because of a nonstandard character), so Claude helped me convert the encoding using "iconv -f cp437 -t utf-8" in the terminal
- When I tried loading in my json file to javascript, the web console gave me a CORS error, which Claude helped me fix by giving me the command to run a server on localhost:8000 (python3 -m http.server 8000)
- Occasional advice, particularly for how to align html elements in CSS and pointing out bugs (one in particular where unchecking both checkboxes caused the Super PAC label to print twice and a label to clip in the top left corner, I had no idea why that was happening)
- Licensing: the data is under a non-commercial license, and my work (derived from their data) needed to explicitly state that the license carries forward to my work, and Claude helped me with that