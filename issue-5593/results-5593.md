# axe-core issue 5593: screen reader results

Test pages: [index](https://intopia.github.io/exercise/aria-hidden-5593/index.html) (update this link to wherever the pages end up)

For each case: can you read the heading and reach and use the button (read-all, arrow keys and Tab)? Fill in "read" or "hidden", plus anything odd.

| Case | Method | JAWS + Chrome | NVDA + Firefox | NVDA + Chrome | VoiceOver + Safari |
| --- | --- | --- | --- | --- | --- |
| 1. Control | Read all | | | | |
|  | Next item (arrows / VO + Right) | | | | |
|  | Tab to button | | | | |
| 2. body | Read all | | | | |
|  | Next item (arrows / VO + Right) | | | | |
|  | Tab to button | | | | |
| 3. html | Read all | | | | |
|  | Next item (arrows / VO + Right) | | | | |
|  | Tab to button | | | | |
| 4. iframe body (Frame button only) | Read all | | | | |
|  | Next item (arrows / VO + Right) | | | | |
|  | Tab to button | | | | |
| 5. iframe html (Frame button only) | Read all | | | | |
|  | Next item (arrows / VO + Right) | | | | |
|  | Tab to button | | | | |
| Versions | | | | | |

Use "read", "hidden" or "partial", and add details in the notes. For cases 4 and 5, only the "Frame button" inside the iframe is being tested.

## Notes

- 
