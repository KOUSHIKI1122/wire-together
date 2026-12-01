![Wire Together](banner.svg)

# Wire Together

A paper-and-ink toy about Hebbian learning, the idea that neurons that fire together wire together. Fire neurons close together in time and watch their connection grow.

[Try it live](https://koushiki1122.github.io/wire-together/)

## How to use

- Click a neuron to fire it, then click a neighbour a moment later. The link between them thickens each time.
- Strong links pass the signal on, so a small cascade can follow.
- Links you stop using fade away.
- Click empty paper to plant a new neuron.
- **Dreaming** makes neurons fire on their own now and then.
- **Save drawing** exports a PNG. **Download wiring** exports the connection weights.

## Data you can download

Your results can be saved to a CSV on your own device with these columns:

```
neuron_a,neuron_b,weight
```

Weights run from 0 to 1. Only links above a small threshold are exported.

## Privacy

Nothing leaves your browser. Nothing is uploaded to a server of mine.

## Built with

Canvas 2D. A single `index.html`, no build step. To run it locally, open the file in a browser.

## Note

This is a learning tool and a demonstration, not a validated research instrument.

By [Koushiki Roy](https://github.com/KOUSHIKI1122)
