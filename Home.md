
Results from running dive on the image built using Nix.
Commands Used:
nix build .#dockerImage
nix-shell -p dive && gunzip --stdout result > /tmp/image.tar && dive docker-archive:///tmp/image.tar

![image](https://github.com/jossephus/Docker_challenge/assets/46337696/9afa90bd-79a6-46f6-9d52-68dd819b9eb8) 
![image](https://github.com/jossephus/Docker_challenge/assets/46337696/eb933ed9-a9c0-48ed-ba4c-78de620378db) 
![image](https://github.com/jossephus/Docker_challenge/assets/46337696/05f74e8d-2738-4e3f-9af0-b64be4991892)


