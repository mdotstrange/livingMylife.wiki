## Production workflow
* (~~Storyboard for all sequences/songs~~)
* (~~Do second pass on sets with changes/required items/etc for storyboarded scenes~~)
* Do first pass of cutscenes using temp vocals/music
* Hire voice actors to record final vocals
* Animate scenes using final vocals with temp orchestration
* Do final orchestration for songs
* Apply final songs on rendered scenes

## for beat based dancers
1. Bake dance with Humanoid Baker in "BeatSetup" scene (dancer must be at world 0,0,0)

2. Use baked animation in film scene

## For Lumen light rays
* Rays appear through any mesh
* Use Enable/Disable tools when needed

## Scene animation "production"
* Do 2-3 of mocap passes for each song segment
* Cut takes together in Slate for best performance
* Edit in canned animations to smooth out/improve performance

## Questions/To research
* Slow motion Slate cutscene with normal speed audio + lip sync [SOLVED]

## Start sequencing cutscenes before final vocals/music?
* Would be first pass of cutscenes while I wait for final vocals/music
* General timing/length of music won't change?
* Tempo changes and structural changes will throw it off though
* Can just go in and lay in the music, decide how much ambience before and after the song
* Can rough out the structure of the cutscene: Ex. shot on ActorA, shot follows car etc
* Can do a pass to add actors, do rough blocking of scene with actors, base camera work
* Could even do a pass of canned animations for the actors
* Replace appropriate canned parts with mocap that will be recorded when the music/vocals are final
* Break cutscenes into ~45 second pieces to keep the UI snappy

## What does the finished first cutscene pass look like?
* All shots sequenced to the temp music
* All actors/major elements/fx are present, might add more/fine fx in second pass
* Canned animations are used for actors
* Key facial blendshapes are set (sad face for this part, happy face for this part etc)
* Lip sync is present and working
* Facial animation is not present (needs final performance for that)
* Key cutscene shots match storyboard frames, cutaways are added after final are dropped in

## What is added in the second pass?
* Final vocal for lip sync
* Final music to fine cut to
* Motion capture animation
* Fine/detailed fx that require final vocals/music
* Facial blendshape animation/facial animation
* Additional cutaways etc to accentuate final vocals/music

## Notes after starting first pass on first sequence
* Only one cutscene per project file!
* Do not split camera tracks as camera saving goes haywire after
* Do pre-cut audio for song segments
* Keep segments ~30 seconds
* Those LumenRay lights are annoying with transparency

## Notes after first sequence pass 1 finished
* Lumen asset is annoying asf, don't use- made my own fake volumetric rays that works better
* Don't re-use cutscenes, delete and start again to minimize camera fuckiness
* Animating timescale in Slate fucks everything up don't use it- use overcranking for slowmo like in M doll
* UMotion is very handy, use it a lot to customize poses/anims
* Pre-cutting audio makes everything much easier

## Notes after 2 sequences finished
* Degen men rigs have fucked hands- hope that asset creators other models/rigs don't have fucked hands 0_0
* Did some mocap but the suit was wonky root motion was reversed and legs/feet were inaccurate- did the best I could with it
* Tested an animation on Anime hero with a face, his neck came through suit need to modify the mesh
* Need to have a clapper or some way to know what mocap anim is synced with what
* After I get mocap working correctly need to test Unity preview would be useful to prevent geometry intersections
* Not following storyboards really at all- I glance at them but just kinda feel the flow maaaan

## Mocap notes
* its all about the calibration
* 1 Magnetic calibration 2 Steady calibration 3 Check sensor signals 4 Check magnetic sensor signals
* as of rn- have to massage data by bringing into Unity and fixing the clips T poses then modifying them in Umotion
* workspace should have between 40-50 micro-teslas ut
* keep sensors in box, don't touch electronics/metal while wearing sensors- use mouse/keyboard don't touch computer

## Notes after 3 sequences finished
* Seems with mocap can do a sequence in 3 days, was a little tight though so four days prob more realistic for average sequence
* 4 days x 30 songs = 120 days- roughly 4 months- not bad
* though some will take 5 - 7 depending on complexity- so should be around 6 months?

## Mocap massage notes
* Tried a new space with proper magnetometer readings and did proper calibration procedures
* Got cleaner results but still had hand inaccuracy, recalibrated often to minimize drift
* TPose stored in exported fbx's are off so have to edit them
* Created editor script that does %99 of the cleanup for me
* So after fbx export I trim the clips down then do the cleanup
* Had to re-record a mocap session as the upper arm straps were flipping- couldn't clean up bad anim
* Re-recorded and was usable BUT found the broom prop I was using caused the hand sensors to magnetize
* Also when I moved to the right side of the room by an electric piano it affected the sensors- moving capture back into the garage
* Also helps to start every recorded anim with a t-pose
* Export Axis Studio fbx with displacement

## Notes after four sequences finished
* Workflow is...
1. Orchestrate song (1 days work)
2. Make mocap list of animations to capture (10 minutes)
3. Perform mocap clips (1 - 2 hours)
4. Process mocap clips(fix t-poses, add toes etc) (1-2 hours)
5. Animate sequence in Unity/Slate (1-3 days)

* After doing Anime Hero Zero wear he wears a helmet I forgot about facial expressions for DyinInThisCity 0_0 added em in tho
* Remember to use facial expressions! Need to make more for Strange Girl tho

## Notes after six sequences finished
* Sequences are taking an average of 2.5 days per sequence- not bad- can finish the whole thing in 3-4 months at that pace
* Mocap is getting cleaner- just updated by avatar t-pose script so should get cleaner output now
* Experiment with different color maps per sequence like Race to nowhere
* Don't think I'll need two mocap suits for this production- only one of the sequences warrants it
* The music is coming out much better than I thought even with just Ai(Audimee) voices
* Should I get a domain and make a site for the musical?
* Re-exported/fixed SpinningTheGun mocap so can go back and replace for bad hands if I want to
* Once all "music videos" are done make notes for silent "story scenes" in between songs then make them

## Notes after seven sequences finished
* Still some actors I forgot to add facial expressions to
* Mocap export is pretty clean but still some weird shoulder or knee flips
* Experimenting with the idea of hiring dancers to films themselves doing choreography to the songs so I can use video to mocap on it
* Complex slow setups are a bitch so avoid them

## Notes after nine sequences finished
* Slow slate timelines fucking suck maaaaan
* Dynamic bone was slowing the timeline down to nothing was terrible
* remember to remove King of Evil face light- got added when I updated his prefab with cloth colliders
* Remember strobes and facial expressions
* Got the mocap workflow down well now

## Notes after ten sequences done
* So far so good- trying to balance the energy/vibe between songs and sections- its like a visual album
* I could do the whole thing alone- all voices me using Audimee, all mocap by me, all scenes directed/animated by me- pretty exciting

## Notes after eleven sequences done
* went back and read through these notes- doing the first pass using canned anim was a dumb idea I haven't been doing as the camera work depends on the animations so if I made a sequence using canned the camera work would be for that canned anim sequence if I added the mocap anim later I'd have to them adjust/change all the camera work which would be a waste of time so I'm doing the mocap as I go
* Going to try Slack for team chat- I used Slack before discord but stopped using it years back- discord is a mess of public server stuff/personal stuff/work stuff/scammers etc so going to try moving work to slack so there's no distractions

## Notes after twenty six sequences done
* overall production is pretty smooth, had some mocap hiccups solved by disconnecting/reconnecting the sensors and calibrating several times also got some mocap fatigue feeling like running out of choreography ideas for songs with not much action with
female characters so used canned animation instead of mocap for these parts/sequence and it works out well as it gives a different calmer vibe
* Hired One-Card to do the subtitles for the film- doing them karaoke style with the active word highlighted and they will be burned into the release
* Hired "Yeltsin is Illuminati" to mix the film, have just sent him stems for one song as a workflow test going to send him all the stuff in the new year(2025) as it is December 14th 2024 now
* At one point two mocap sensors were not working/malfunctioning and I thought I was going to have to replace them but them they just both started working normally again
* On the next musical I probably won't do the mocap/choreography myself- probably hire professional dancers/choreography and rent/hire out a mocap studio that has a Vicon setup so they can deal with all the technical blah
* 26/31 of the films sequences are complete now- the current running time is 81 minutes- final should be around 90-100 minutes

