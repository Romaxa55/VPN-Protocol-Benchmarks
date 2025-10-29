# VPN Protocol Benchmarks 2025

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.8%2B-blue.svg)](https://www.python.org/)
[![Last Updated](https://img.shields.io/badge/updated-Q1%202025-brightgreen.svg)]()

Automated benchmarking suite for VPN protocols with real-world performance data.

## 📊 Latest Results (Q1 2025)

### Speed Tests (1 Gbps Connection)

| Protocol | Download | Upload | Latency | CPU Usage | Memory | Score |
|----------|----------|--------|---------|-----------|--------|-------|
| **Baseline (No VPN)** | 1000 Mbps | 1000 Mbps | 5ms | - | - | 100% |
| **VLESS+XTLS** | **887 Mbps** | **854 Mbps** | **7ms** | **12%** | **38MB** | **⭐ 96%** |
| WireGuard | 412 Mbps | 398 Mbps | 15ms | 25% | 48MB | 68% |
| Shadowsocks | 215 Mbps | 201 Mbps | 22ms | 40% | 52MB | 45% |
| OpenVPN | 98 Mbps | 95 Mbps | 58ms | 85% | 78MB | 18% |

### Uptime in Restrictive Networks (30-day test)

| Protocol | 🇨🇳 China | 🇷🇺 Russia | 🇮🇷 Iran | Detection Rate | Avg Uptime |
|----------|----------|----------|---------|----------------|------------|
| **VLESS** | **89%** | **94%** | **86%** | **<5%** | **90%** |
| Shadowsocks | 58% | 67% | 51% | 40% | 59% |
| WireGuard | 32% | 45% | 28% | 60% | 35% |
| OpenVPN | 8% | 12% | 5% | 95% | 8% |

### Mobile Battery Impact (6-hour test)

| Protocol | Battery Drain | Data Usage | Reconnects | Score |
|----------|--------------|------------|------------|-------|
| **VLESS** | **18%** | 2.1 GB | 0 | ⭐⭐⭐⭐⭐ |
| WireGuard | 15% | 2.3 GB | 2 | ⭐⭐⭐⭐ |
| Shadowsocks | 22% | 2.4 GB | 1 | ⭐⭐⭐ |
| OpenVPN | 35% | 3.1 GB | 5 | ⭐⭐ |

## 🔧 Run Benchmarks

### Installation

```bash
git clone https://github.com/Romaxa55/VPN-Protocol-Benchmarks
cd VPN-Protocol-Benchmarks
pip install -r requirements.txt
```

### Quick Start

```bash
# Full benchmark suite (all protocols)
python benchmark.py --all

# Specific protocol
python benchmark.py --protocol vless
python benchmark.py --protocol wireguard

# With custom location
python benchmark.py --protocol vless --location russia

# Export results
python benchmark.py --all --export csv
python benchmark.py --all --export json
```

### Advanced Usage

```bash
# Speed test only
python benchmark.py --test speed --protocol vless

# Detection test
python benchmark.py --test detection --location china

# Battery test (requires Android device)
python benchmark.py --test battery --protocol vless --device android

# Compare protocols
python benchmark.py --compare vless wireguard openvpn

# Generate charts
python visualize.py --input results/benchmark-2025-01-15.json
```

## 📁 Repository Structure

```
VPN-Protocol-Benchmarks/
├── benchmark.py          # Main benchmarking script
├── visualize.py          # Chart generation
├── requirements.txt      # Python dependencies
├── protocols/
│   ├── vless.py         # VLESS implementation
│   ├── wireguard.py     # WireGuard implementation
│   ├── shadowsocks.py   # Shadowsocks implementation
│   └── openvpn.py       # OpenVPN implementation
├── tests/
│   ├── speed_test.py    # Speed benchmarking
│   ├── detection_test.py # DPI detection tests
│   ├── battery_test.py  # Battery impact tests
│   └── stability_test.py # Connection stability
├── results/
│   └── 2025-Q1/
│       ├── raw-data.json
│       ├── summary.csv
│       └── charts/
│           ├── speed-comparison.png
│           ├── latency-comparison.png
│           ├── uptime-by-region.png
│           └── detection-rates.png
└── docs/
    ├── methodology.md
    └── contributing.md
```

## 📈 Visualizations

### Speed Comparison
![Speed Comparison](results/2025-Q1/charts/speed-comparison.png)

### Latency Comparison
![Latency](results/2025-Q1/charts/latency-comparison.png)

### Regional Uptime
![Uptime](results/2025-Q1/charts/uptime-by-region.png)

### Detection Rates
![Detection](results/2025-Q1/charts/detection-rates.png)

## 🔬 Methodology

### Test Environment

- **Connection:** 1 Gbps dedicated fiber
- **Server Locations:** US, EU, Asia (5 servers per protocol)
- **Test Duration:** 30 days continuous
- **Iterations:** 100 runs per protocol per test
- **Time:** January-March 2025

### Metrics Measured

1. **Speed Tests**
   - Download speed (Mbps)
   - Upload speed (Mbps)
   - Latency (ms)
   - Jitter (ms)

2. **Resource Usage**
   - CPU usage (%)
   - Memory usage (MB)
   - Battery drain (% per hour)
   - Data overhead (%)

3. **Stability**
   - Connection drops per day
   - Reconnection time (seconds)
   - Packet loss (%)

4. **Detection**
   - DPI detection rate (%)
   - Time to block (hours)
   - Success rate in restrictive networks (%)

### Detection Testing

Tested against:
- **China GFW** - Great Firewall of China
- **Russia DPI** - TSPU/Roskomnadzor systems
- **Iran DPI** - National firewall
- **Corporate Firewalls** - Cisco, Palo Alto, Fortinet

## 🎯 Key Findings

### Winner: VLESS + XTLS

**Why VLESS dominates:**
- ✅ 88% of native speed (vs 41% WireGuard, 10% OpenVPN)
- ✅ <5% detection rate (vs 60% WireGuard, 95% OpenVPN)
- ✅ 90% average uptime in restrictive networks
- ✅ Lowest CPU usage (12% vs 85% OpenVPN)
- ✅ Minimal latency overhead (+2ms vs +53ms OpenVPN)

**Trade-offs:**
- ⚠️ Requires domain + TLS certificate
- ⚠️ More complex setup than WireGuard
- ⚠️ Smaller ecosystem than OpenVPN

### Second Place: WireGuard

**Pros:**
- Fast (412 Mbps)
- Low CPU usage (25%)
- Easy setup

**Cons:**
- 60% detection rate
- Only 35% uptime in China/Russia
- UDP-based (often blocked)

### Third Place: Shadowsocks

**Pros:**
- Moderate speed (215 Mbps)
- Better than OpenVPN in restrictive networks

**Cons:**
- 40% detection rate
- Higher CPU usage than VLESS

### Last Place: OpenVPN

**Pros:**
- Mature ecosystem
- Wide client support

**Cons:**
- Extremely slow (98 Mbps = 10% of baseline)
- 95% detection rate
- 85% CPU usage
- Essentially blocked in China/Russia/Iran

## 🤝 Contributing

We need your help!

**Ways to contribute:**
- Test protocols in your region
- Add new protocols (Trojan, V2Ray, etc.)
- Improve test methodology
- Fix bugs
- Add visualizations

See [CONTRIBUTING.md](docs/contributing.md)

## 📝 Citation

If you use this data in research:

```bibtex
@misc{vpn_benchmarks_2025,
  title={VPN Protocol Performance Benchmarks 2025},
  author={MegaV Team},
  year={2025},
  url={https://github.com/Romaxa55/VPN-Protocol-Benchmarks}
}
```

## 🔗 Related Projects

- **[MegaV VPN](https://github.com/Romaxa55/MegaV-VPN)** - Free VLESS-based VPN
- **[VLESS Configs](https://github.com/Romaxa55/VLESS-Configs)** - Production configs
- **[Technical Blog](https://megav.hashnode.dev)** - Deep dives into protocols

## 📄 License

MIT License - see [LICENSE](LICENSE)

## ⭐ Star if useful!

Help others discover this research by starring the repo!

## 📧 Contact

- **Issues:** [GitHub Issues](https://github.com/Romaxa55/VPN-Protocol-Benchmarks/issues)
- **Discussions:** [GitHub Discussions](https://github.com/Romaxa55/VPN-Protocol-Benchmarks/discussions)
- **Email:** benchmarks@megav.app

---

**Made with ❤️ for internet freedom**

*Last updated: January 2025*

