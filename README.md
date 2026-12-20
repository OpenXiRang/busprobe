<div align="center">

<h1>busprobe</h1>

<p>
  <a href="https://github.com/OpenXiRang/xrspec"><img alt="spec" src="https://img.shields.io/badge/xrspec-v2.0.0-4C6A92?style=flat-square"></a>
  <img alt="layer" src="https://img.shields.io/badge/layer-L3b-2E3440?style=flat-square">
</p>

<p><sub>AXI delay fault injector and <code>XR-SCHED-001</code> scheduling stability verification probe.</sub></p>

</div>

---

### Scope

| Capability | Description |
| :--: | :--: |
| `AxiDelay` | Pass-through, fixed, LFSR pseudo-random latency, and burst backpressure injection |
| `SchedProbe` | Detects cross-boundary combinational loops and lifted implicit conditions |

### Verify

```console
$ ran test busprobe
```

### License

Licensed under [MIT](LICENSE-MIT), [Apache-2.0](LICENSE-APACHE), or [MulanPSL-2.0](LICENSE-MULAN).
