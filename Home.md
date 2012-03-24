## Branches

- master or quagga

    This branch represents the quagga mainline (branch _master_ on git://git.sv.gnu.org/quagga.git).

- google-bgp-multipath

    The _bgp-multipath_ branch from https://code.google.com/p/google-quagga/, brought up to date with respect to _quagga_.

- google-is-is

    The _is-is_ branch from https://code.google.com/p/google-quagga/, brought up to date with respect to _quagga_.

- quagga-osr

    Patches to _quagga_ by OSR, which are being fed back upstream individually.

- osr

    The merged result of all the branches above.

- osr-integ

    Branch that contains everything that is in _osr_, except patches from OSR that are being fed back to the relevant upstream branch (e.g., _quagga-osr_). The _osr-integ_ branch could potentially yield cleaner git history than the _osr_ branch, we'll see...
