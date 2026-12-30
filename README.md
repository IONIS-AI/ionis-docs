# ionis-docs

Documentation site for the **IONIS** (Ionospheric Neural Inference System) project.

Built with [MkDocs Material](https://squidfunk.github.io/mkdocs-material/).

## About IONIS

IONIS is a machine learning system that predicts HF radio propagation using real-world observations. Instead of relying solely on theoretical ionospheric models, IONIS learns from billions of heterogeneous observations (WSPR, RBN, Contest Logs) harmonized through a Z-normalized signal-to-noise architecture.

**Published model:** IONIS V22-gamma + PhysicsOverrideLayer. The next model, V28-Spectre, has not been trained yet
- IonisGate architecture (205,621 parameters, 17 features)
- Trained on 38.7M rows: WSPR + DXpedition (50x) + Contest
- Training-source split: Pearson +0.459, RMSE 0.835σ. This measures fit, not generalisation
- **Independent data (PSK Reporter, 8,366,893 paths): Pearson +0.021**, RMSE about 10 dB. The model does not generalise yet
- Rule-based tests: KI7MT 17/17, TST-900 9/11
- PhysicsOverrideLayer: deterministic high-band night closure clamp
- Checkpoint format: safetensors (805 KB)

## Local Development

```bash
git clone https://github.com/IONIS-AI/ionis-docs.git
cd ionis-docs
pip install -r requirements.txt
mkdocs serve
```

The site will be available at `http://127.0.0.1:8000/`.

## Related Repositories

| Repository | Purpose |
|------------|---------|
| [ionis-training](https://github.com/IONIS-AI/ionis-training) | PyTorch model training and validation |
| [ionis-validate](https://github.com/IONIS-AI/ionis-validate) | Model validation suite (PyPI) |
| [ionis-apps](https://github.com/IONIS-AI/ionis-apps) | Go data ingesters (WSPR, solar, contest, RBN, PSKR) |
| [ionis-core](https://github.com/IONIS-AI/ionis-core) | The data spec, schemas, silver build and checks |
| [ionis-cuda](https://github.com/IONIS-AI/ionis-cuda) | CUDA signature embedding engine |
| [ionis-hamstats](https://github.com/IONIS-AI/ionis-hamstats) | ham-stats.com publishing |

## License

GPLv3 — See [LICENSE](LICENSE) for details.

## Author

Greg Beam, KI7MT

---

*Built for amateur radio operators who want propagation predictions based on what actually happened, not what theory says should happen.*
