# KXray timelines

**[Open the interactive timeline](https://wangsifeng-tora.github.io/kxray-timelines/)** · [DP 0](https://wangsifeng-tora.github.io/kxray-timelines/#rank0) · [DP 1](https://wangsifeng-tora.github.io/kxray-timelines/#rank1)

## DeepSeek V4.1 Flash · Layer 0 · AMD MI355X

Explore one concurrent HIP Graph replay on two GPUs, with vLLM 0.35.0, TP1 DP2 and 4,096 prefill tokens per GPU. The web viewer loads only the selected rank. Each rank includes all 23 kernels, 443,016 workgroups and 1,592,864 waves across 256 CUs and 8,192 SIMD slots. Time starts at the first measured wave on each GPU; the two clock origins are independent.

- **Scroll** through slots. **Ctrl/⌘ + wheel** zooms at the pointer. Zoom out to see all 256 CUs. Drag horizontally to pan.
- Click an operation in the time axis to focus it. Use `[` and `]` to step through launches. Double-click or press `0` to reset.
- Press `W` to switch between SIMD slots and workgroup order. Hover a wave for hardware placement and timestamps.
- Expand **Measurement & raw records** to see replay statistics or export the data.

The first three launches cover the four-stream input broadcast and pre-attention mHC. Input RMSNorm follows separately. The capture ends at the attention output projection, before post-attention residual mixing, the FFN and MoE.

For offline use, [download the self-contained HTML](https://github.com/wangsifeng-tora/kxray-timelines/raw/refs/heads/main/timeline.html) and open it in a recent browser. It contains the same wave records for both ranks.
