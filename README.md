# localhost:8000

An independent AI lab. Building things that might matter.

Build many. Learn fast. Find the one that matters.

## Experiments

| Name | Status | What it is |
| --- | --- | --- |
| [GAZE UI](https://gazeui.app) | building | Use an Android phone with your eyes, face and voice |

## Run the site

It's one HTML file with no dependencies and no build step.

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Edit it

Everything that changes lives in the `LAB` object at the top of `index.html`:

- `experiments`: one entry each, with a status of `building`, `live` or `shelved`
- `links`: how people reach the lab

## Credits

Set in [Recursive](https://github.com/arrowtype/recursive), licensed under the SIL Open Font License 1.1.
