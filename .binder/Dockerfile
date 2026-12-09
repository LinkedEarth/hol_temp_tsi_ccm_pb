# Binder uses the Quay image built from the repository's root Dockerfile.
# Keep this tag aligned with the Quay build trigger for the main branch.
FROM quay.io/jordanplanders/hol_temp_tsi_ccm_pb:main

# Include the exact book revision selected by Binder, with writable files.
COPY --chown=1000:100 . /home/jovyan/
WORKDIR /home/jovyan
