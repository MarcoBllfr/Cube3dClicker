<script>
  import * as THREE from 'three';
  import * as SC from 'svelte-cubed';

  let clickCount = $state(0);
  let width =$state(1);
  let height=$state(1);
  let depth =$state(1);

  //light direction
  let lx= $state(1);
  let lz=$state(1);
  let ly=$state(5);


 $effect(() => {
    if (clickCount >= 3) {
    width = 5;
    height = 2;
    depth = 8;
  }
  })
</script>

<div class="space-y-4">

  
  <p class="text-xl font-bold">click Count: {clickCount}</p>

  
  <div class="relative w-full h-[500px] border">

    <SC.Canvas
      antialias
      background={new THREE.Color('papayawhip')}
      shadows
      fog={new THREE.FogExp2('papayawhip', 0.1)}
      
    >
      <SC.Mesh
        geometry={new THREE.BoxGeometry()}
        material={new THREE.MeshStandardMaterial({ color: 0x00ccff })}
        scale={[width, height, depth]}
        on:click = {()=> console.log("click")}
        castShadow
      />
      <SC.PerspectiveCamera position={[1, 1, 3]} />
      <SC.OrbitControls enableZoom={true} />
      <SC.AmbientLight intensity={0.6} />
      <SC.DirectionalLight intensity={0.8} position={[lx, lz, ly]} shadow={{ mapSize: [2048, 2048] }}/>
      <SC.Group position={[0, -height / 2, 0]}>
	<SC.Mesh
		geometry={new THREE.PlaneGeometry(50, 50)}
		material={new THREE.MeshStandardMaterial({ color: 'burlywood' })}
		rotation={[-Math.PI / 2, 0, 0]}
		receiveShadow
	/>

	<SC.Primitive
		object={new THREE.GridHelper(50, 50, 0x444444, 0x555555)}
		position={[0, 0.001, 0]}
	/>
</SC.Group>
    </SC.Canvas>

  </div>

</div>

