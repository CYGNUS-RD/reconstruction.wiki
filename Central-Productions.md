<table align="center"><tr><td align="center" width="9999">

# Central RECO productions

| **Name** | **git branch** | **Frozen Git Tag** | **Location at LNGS** |
| ---------|----------------|--------------------|------------------------|
| Winter 22| [autumn21](https://github.com/CYGNUS-RD/reconstruction/tree/autumn21)       | [Winter22](https://github.com/CYGNUS-RD/reconstruction/tree/Winter22) | `/nfs/cygno2/CYGNO_RECO/Winter22Prod` |
| Summer 22 | [summer22](https://github.com/CYGNUS-RD/reconstruction/tree/summer22) | [Summer22](https://github.com/CYGNUS-RD/reconstruction/tree/Summer22) | `/nfs/cygno2/CYGNO_RECO/Summer22Prod/bkgdata` |

</td></tr></table>

* The **git branch** identifies the developing branch of the code (evolving), i.e. the major type of algorithms used
* The **Frozen Git Tag** identifies the snapshot of the code and configs used to make a given production, for reproducibility



<table align="center"><tr><td align="center" width="9999">

# Central Post-Processing productions

| **Post processing contents** | **Frozen Git Tag** | **Location at LNGS** | **Notes** |
| -----------------------------|--------------------|----------------------|-----------|
| Regression energy | [Winter22-pp1](https://github.com/CYGNUS-RD/reconstruction/tree/Winter22-pp1) | `/nfs/cygno2/CYGNO_RECO/Winter22Prod/friends-pp1/` | [Link to presentation](https://agenda.infn.it/event/30558/contributions/164981/attachments/88942/119306/2022-03-10-LimeEnergyRegressionUpdate.pdf) |

</td></tr></table>

The friend trees are additional variables computed on top of the trees of a given reco tag. The naming convention for the tag is the following: `<recotag>-pp<X>`, with X=progressive number.
