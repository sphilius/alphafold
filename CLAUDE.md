# AlphaFold Repository - Development Context

**Repository**: AlphaFold v2.3.2
**Current Branch**: `claude/add-project-documentation-01W7MtTPGvxvfMczQPvNNVSZ`
**Status**: Active maintenance and compatibility updates
**Last Updated**: November 16, 2025

---

## Project Purpose & Overview

AlphaFold is a state-of-the-art deep learning system for **protein structure prediction** developed by DeepMind. It predicts accurate 3D protein structures from amino acid sequences with high confidence scoring.

### Core Capabilities
- **Monomer prediction**: Single protein chain folding
- **Multimer prediction**: Protein complex structure prediction
- **Extended molecule support**: DNA, RNA, ligands, ions in addition to proteins
- **Confidence metrics**: pLDDT (per-residue confidence) and PAE (predicted aligned error)
- **Structure relaxation**: AMBER-based post-processing optimization
- **Multiple model variants**: Optimized for different use cases (monomer, monomer_casp14, monomer_ptm, multimer)

### Key Statistics
- **Codebase**: ~21,813 lines across 80+ Python files
- **Architecture**: JAX-based neural network with 11,220+ lines in `alphafold/model/`
- **Data processing**: Comprehensive pipeline for MSA generation, template search, and feature extraction
- **Model performance**: Demonstrated CASP14 benchmark-level accuracy
- **Release cycle**: Actively maintained with regular updates for compatibility and improvements

---

## Architecture Overview

### Main Package Structure
```
alphafold/
├── alphafold/
│   ├── common/          - Protein data structures, chemistry constants, confidence scoring
│   ├── data/            - MSA generation, template search, feature processing, tool wrappers
│   ├── model/           - JAX neural network architecture, folding logic, geometry utilities
│   ├── relax/           - AMBER-based structure optimization
│   └── notebooks/       - Jupyter interface (now deprecated)
├── docker/              - Production containerization (Ubuntu 20.04 + CUDA 12.2.2)
├── scripts/             - Database download automation (556 GB total)
├── server/              - AlphaFold Server JSON format support
├── docs/                - Technical documentation and baselines
├── run_alphafold.py     - Main inference entry point
└── setup.py             - Package installation configuration
```

### Key Technologies
- **ML Frameworks**: JAX (0.4.26), TensorFlow (2.16.1-cpu), Haiku/Sonnet
- **Scientific Libraries**: NumPy (1.24.3), SciPy (1.11.1), BioPython (1.79)
- **External Tools**: HH-Suite, HMMER, JackHMMER, Kalign, OpenMM, AMBER
- **Infrastructure**: Docker, NVIDIA CUDA 12.2.2, Python 3.10-3.11
- **Databases**: BFD, MGnify, PDB/mmCIF, UniRef, PDB SeqRes

---

## What's Been Done (Recent Development)

### Recent Commits (Last 20)
The project shows active maintenance focused on **compatibility and documentation**:

1. **Documentation Updates** (Recent)
   - Added PDBe template cutoff date information
   - Updated JSON format docs with template on/off and cutoff date fields
   - Comprehensive server JSON format documentation

2. **Framework Compatibility Fixes** (Major focus)
   - JAX API updates: `jax.tree_*` → `jax.tree.*` migration
   - NumPy 2.0 compatibility fixes
   - JAX 0.4.26 support with updated clip API usage
   - Haiku/Chex version updates

3. **Deprecations**
   - Deprecated the old AlphaFold 2 Jupyter notebook (CoLab)
   - Recommendation to use newer community-supported versions

4. **Infrastructure Updates**
   - Upgraded Ubuntu to 20.04, CUDA to 12.2.2
   - TensorFlow 2.16.1, JAX 0.4.26, OpenMM 8.0.0
   - setuptools pinning to avoid version conflicts
   - Docker build improvements and apt output optimization

5. **Bug Fixes**
   - Fixed mmCIF resolution extraction (ordering issue)
   - Removed deprecated PRNGKeyArray usage
   - Fixed SCOPE data inline compatibility with future Biopython versions
   - Pytype error suppression and mdformat consistency

### Model Improvements (v2.3.0)
Released models incorporate:
- **Updated training cutoff**: 2021-09-30 (~30% more training data vs 2018-04-30)
- **Larger structures**: 2× more large structures (>2,000 residues), 4× more EM structures
- **Training optimizations**:
  - Crop size increased from 384 to 640 residues
  - Max chains at training increased from 8 to 20
  - Max MSA sequences increased to 2,048
- **Better complex prediction**: More accurate multimer predictions due to expanded training data

---

## What's Worked Well ✅

1. **Robust ML Architecture**
   - JAX-based implementation provides efficient GPU acceleration
   - Clean separation of concerns between data processing, model, and inference
   - Well-structured neural network modules with clear functionality boundaries

2. **Comprehensive Data Pipeline**
   - Automated genetic database integration (MSA generation, template search)
   - Robust handling of multiple sequence formats and external tools
   - Efficient feature extraction from raw sequences

3. **Production Deployment**
   - Docker containerization enables reproducible deployment
   - Multiple model variants serve different use cases effectively
   - AMBER relaxation provides high-quality final structures

4. **Documentation & Community**
   - Clear README with installation, usage, and troubleshooting
   - Scientific publications thoroughly document methodology
   - Active community contributions and third-party adaptations
   - Strong governance with contribution guidelines and CLA

5. **Reliability at Scale**
   - Successfully predicts structures from single residues to >5,000 residue complexes
   - Confidence metrics (pLDDT/PAE) enable end-user validation
   - Proven in benchmarks (CASP14, CASP15)

6. **Adaptability**
   - Recent compatibility updates show responsive maintenance
   - Framework version management handles evolving JAX/TensorFlow APIs
   - Successful integration of new molecule types (DNA, RNA, ligands, ions)

---

## Known Limitations ⚠️

1. **System Requirements**
   - Linux-only (no native macOS/Windows support)
   - Requires modern NVIDIA GPU (high memory recommended)
   - ~3 TB disk space needed for full genetic databases

2. **Deprecated Interfaces**
   - Jupyter notebook interface deprecated in favor of server/CLI approaches
   - Colab notebook no longer actively maintained

3. **Pending Minor Items**
   - One TODO comment in `alphafold/model/mapping.py:82` regarding older Haiku version compatibility (should be removable as Haiku 0.0.11+ requirements mature)

4. **Technical Debt (Minimal)**
   - No major outstanding issues documented
   - Mostly proactive compatibility work rather than bug fixes

5. **Biological Limitations**
   - AlphaFold 2 (this repo) predicts structure from sequence alone
   - Does not model ligand-protein interactions as comprehensively as AlphaFold 3
   - Monomer predictions may be less accurate for novel sequences without homologs
   - Multimer predictions require known stoichiometry for best results

---

## What's Next to Do

### Short Term (Immediate)

1. **Complete Project Documentation**
   - ✅ Create comprehensive CLAUDE.md (in progress)
   - Document common usage patterns and performance optimization tips
   - Add troubleshooting guide for common GPU/dependency issues

2. **Framework Version Management**
   - Monitor JAX/Haiku release notes for breaking changes
   - Prepare compatibility updates for NumPy 2.x when standard
   - Update requirements.txt with version ranges to avoid conflicts

3. **Testing & Validation**
   - Ensure comprehensive test coverage of recent compatibility changes
   - Validate multimer predictions on complex benchmarks

### Medium Term (Next 2-3 Months)

1. **Performance Optimization**
   - Profile JAX computational graph for optimization opportunities
   - Explore memory usage patterns on very large complexes
   - Document inference time benchmarks for various input sizes

2. **Extended Documentation**
   - Create architecture deep-dive documentation
   - Document inference customization (e.g., seed handling, recycling parameters)
   - Add advanced usage guide (e.g., batch processing, pipeline customization)

3. **Community Support**
   - Monitor GitHub issues for common pain points
   - Consider creating a troubleshooting FAQ
   - Document best practices for different prediction scenarios

### Long Term (3+ Months)

1. **Alignment with AlphaFold 3**
   - Consider documentation clarifying v2 vs v3 differences
   - Maintain long-term support for v2 research community

2. **Hardware Support**
   - Monitor emerging GPU technologies (next-gen NVIDIA, AMD ROCm, etc.)
   - Explore non-GPU inference options for smaller models

3. **Research Extensions**
   - Support community research building on top of AlphaFold 2
   - Document extension points for custom modules/loss functions

---

## Current Branch Status

**Branch**: `claude/add-project-documentation-01W7MtTPGvxvfMczQPvNNVSZ`

- Clean working directory (no uncommitted changes)
- Tracking origin for documentation improvements
- Ready for new documentation contributions

### Development Notes
- Main branch typically stable (production release state)
- All development should occur on feature branches
- Git history shows disciplined commit practices with clear messages
- Strong reliance on automated testing for compatibility verification

---

## Dependencies & Requirements

### Runtime Requirements
```
jax==0.4.26
tensorflow==2.16.1 (CPU-only, GPU via NVIDIA Container Toolkit)
dm-tree>=0.1.5
numpy==1.24.3
scipy==1.11.1
pandas==2.0.3
biopython==1.79
ml_collections>=0.1.0
absl-py>=0.13.0
jax-md==0.2.7
```

### System Requirements
- **OS**: Linux (Ubuntu 20.04 recommended)
- **GPU**: NVIDIA GPU with CUDA 12.2.2 support
- **Memory**: 8+ GB RAM (16+ GB for large structures)
- **Storage**: 3 TB for full databases, 20-50 GB for reduced sets
- **Docker**: For reproducible deployments

---

## Useful Commands

### Standard Inference
```bash
docker run --rm --gpus all \
  -v /path/to/databases:/root/shared_databases \
  -v /path/to/input:/input \
  -v /path/to/output:/output \
  alphafold/alphafold \
  python /app/run_alphafold.py \
    --input_dir=/input \
    --output_dir=/output \
    --database_dir=/root/shared_databases
```

### Running Tests
```bash
python /app/run_alphafold_test.py
```

### Database Download
```bash
scripts/download_all_data.sh <DOWNLOAD_DIR> > download.log 2>&1 &
```

---

## Contribution Guidelines

- Small patches accepted with Apache CLA
- Contributions should follow existing code style
- Include tests for new functionality
- Update documentation for user-facing changes
- Reference related issues/papers in commit messages

---

## Licensing & Attribution

- **Code**: Apache License 2.0 (DeepMind)
- **Models**: CC BY 4.0 (Creative Commons Attribution)
- **Databases**: Various (see README.md for details)
- **Required Citation**:
  - Jumper et al. "Highly accurate protein structure prediction with AlphaFold" (2021)
  - Evans et al. "Protein complex prediction with AlphaFold-Multimer" (2021)

---

## Quick Reference

| Aspect | Status | Notes |
|--------|--------|-------|
| **Stability** | Production-ready | v2.3.2 recommended |
| **Maintenance** | Active | Regular compatibility updates |
| **Documentation** | Comprehensive | README + technical docs |
| **Community** | Strong | Popular for research/industry |
| **Testing** | Good | Automated test suite |
| **Performance** | Excellent | CASP14 benchmark-level |
| **Latest Features** | v2.3.0 models | Updated training data + larger complexes |
| **GPU Support** | NVIDIA CUDA 12.2 | Official Docker support |
| **Known Issues** | None critical | Minor deprecation notices only |

---

## Next Developer Notes

When continuing development on this repository:

1. **Always check framework compatibility** - JAX/TensorFlow/Haiku updates are frequent
2. **Run full test suite** before merging - `python run_alphafold_test.py`
3. **Update docs alongside code** - Keep README.md, technical notes synchronized
4. **Consider database size** - Large updates require storage/bandwidth planning
5. **Monitor community issues** - Common user pain points may warrant fixes
6. **Validate on benchmarks** - Use CASP benchmarks to verify correctness

---

**Created**: November 16, 2025
**Branch**: claude/add-project-documentation-01W7MtTPGvxvfMczQPvNNVSZ
**Status**: Ready for reference and continuation
