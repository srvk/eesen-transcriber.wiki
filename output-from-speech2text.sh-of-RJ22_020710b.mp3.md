```
vagrant@vagrant:~/tools/eesen-offline-transcriber$ ./speech2text.sh /vagrant/RJ22_020710b.mp3 
./speech2text.sh /vagrant/RJ22_020710b.mp3
mkdir -p `dirname build/audio/base/RJ22_020710b.wav`
sox src-audio/RJ22_020710b.mp3 -c 1 build/audio/base/RJ22_020710b.wav rate -v 16k
rm -rf `dirname build/diarization/RJ22_020710b/show.s.seg`
mkdir -p `dirname build/diarization/RJ22_020710b/show.s.seg`
echo "RJ22_020710b 1 0 1000000000 U U U 1" >  `dirname build/diarization/RJ22_020710b/show.s.seg`/show.uem.seg;
./scripts/diarization.sh build/audio/base/RJ22_020710b.wav `dirname build/diarization/RJ22_020710b/show.s.seg`/show.uem.seg show.s.seg;
#####################################################
#   show
#####################################################
***none=none
***none=add
***none=remplace
show = show
info[info] 	 ====================================================== 
info[program] 	 name = MSegInit
info[info] 	 ------------------------------------------------------ 
info[show] 	 [options] show
info[show] 	 show = show
info[ParameterFeature-Input] 	 --fInputMask 	 Features input mask = build/audio/base/RJ22_020710b.wav
info[ParameterFeature-Input] 	 --fInputDesc 	 Features info (type[,s:e:ds:de:dds:dde,dim,c:r:wSize:method]) = audio2sphinx,1:1:0:0:0:0,13,0:0:0:0
info[ParameterFeature-Input] 	 	 type [sphinx,spro4,htk,gztxt,audio2sphinx] = audio2sphinx (4)
info[ParameterFeature-Input] 	 	 static [0=not present,1=present ,3=to be removed] = 1
info[ParameterFeature-Input] 	 	 energy [0,1,3] = 1
info[ParameterFeature-Input] 	 	 delta [0,1,2=computed on the fly,3] = 0
info[ParameterFeature-Input] 	 	 delta energy [0,1,2=computed on the fly,3] = 0
info[ParameterFeature-Input] 	 	 delta delta [0,1,2,3] = 0
info[ParameterFeature-Input] 	 	 delta delta energy [0,1,2,3] = 0
info[ParameterFeature-Input] 	 	 file dim = 13
info[ParameterFeature-Input] 	 	 normalization, center [0,1] = 0
info[ParameterFeature-Input] 	 	 normalization, reduce [0,1] = 0
info[ParameterFeature-Input] 	 	 normalization, window size = 0
info[ParameterFeature-Input] 	 	 normalization, method [0 (segment), 1 (cluster), 2 (sliding), 3 (warping)] =0
info[info] 	 ------------------------------------------------------ 
info[ParameterSegmentationFile-Input] 	 --sInputMask 	 segmentation mask = build/diarization/RJ22_020710b/show.uem.seg
info[ParameterSegmentationFile-Input ([seg,bck,ctl,saus.seg,seg.xml,media.xml],[ISO-8859-1,UTF8])] 	 --sInputFormat 	 segmentation format = seg,ISO-8859-1
info[ParameterSegmentationFile-Output] 	 --sOutputMask 	 segmentation mask = ./build/diarization/RJ22_020710b/show.i.seg
info[ParameterSegmentationFile-Output ([seg,bck,ctl,saus.seg,seg.xml,media.xml],[ISO-8859-1,UTF8])] 	 --sOutputFormat 	 segmentation format = seg,ISO-8859-1
info[info] 	 ------------------------------------------------------ 
[FeatureSet] read : compute data RJ22_020710b // % mem free=0.04936597846092463 used=44 max=910
WARNING[mSegInit] 	 segment end after features end
WARNING[mSegInit] 	 two consecutive features are the same, index = 1
***none=none
***none=add
***none=remplace
show = show
info[info] 	 ====================================================== 
info[program] 	 name = MDecode
info[info] 	 ------------------------------------------------------ 
info[show] 	 [options] show
info[show] 	 show = show
info[ParameterFeature-Input] 	 --fInputMask 	 Features input mask = build/audio/base/RJ22_020710b.wav
info[ParameterFeature-Input] 	 --fInputDesc 	 Features info (type[,s:e:ds:de:dds:dde,dim,c:r:wSize:method]) = audio2sphinx,1:3:2:0:0:0,13,0:0:0:0
info[ParameterFeature-Input] 	 	 type [sphinx,spro4,htk,gztxt,audio2sphinx] = audio2sphinx (4)
info[ParameterFeature-Input] 	 	 static [0=not present,1=present ,3=to be removed] = 1
info[ParameterFeature-Input] 	 	 energy [0,1,3] = 3
info[ParameterFeature-Input] 	 	 delta [0,1,2=computed on the fly,3] = 2
info[ParameterFeature-Input] 	 	 delta energy [0,1,2=computed on the fly,3] = 0
info[ParameterFeature-Input] 	 	 delta delta [0,1,2,3] = 0
info[ParameterFeature-Input] 	 	 delta delta energy [0,1,2,3] = 0
info[ParameterFeature-Input] 	 	 file dim = 13
info[ParameterFeature-Input] 	 	 normalization, center [0,1] = 0
info[ParameterFeature-Input] 	 	 normalization, reduce [0,1] = 0
info[ParameterFeature-Input] 	 	 normalization, window size = 0
info[ParameterFeature-Input] 	 	 normalization, method [0 (segment), 1 (cluster), 2 (sliding), 3 (warping)] =0
info[ParameterFeature-Input] 	 --fInputMemoryOccupationRate 	 memory occupation rate of the feature in the java virtual machine = 0.8
info[info] 	 ------------------------------------------------------ 
info[ParameterSegmentationFile-Input] 	 --sInputMask 	 segmentation mask = ./build/diarization/RJ22_020710b/show.i.seg
info[ParameterSegmentationFile-Input ([seg,bck,ctl,saus.seg,seg.xml,media.xml],[ISO-8859-1,UTF8])] 	 --sInputFormat 	 segmentation format = seg,ISO-8859-1
info[ParameterSegmentationFile-Output] 	 --sOutputMask 	 segmentation mask = ./build/diarization/RJ22_020710b/show.pms.seg
info[ParameterSegmentationFile-Output ([seg,bck,ctl,saus.seg,seg.xml,media.xml],[ISO-8859-1,UTF8])] 	 --sOutputFormat 	 segmentation format = seg,ISO-8859-1
info[info] 	 ------------------------------------------------------ 
info[ParameterModelSet] 	 --tInputMask 	 model mask = models/sms.gmms
info[ParameterTopGaussian] 	 --sTop 	 use top Gaussians (ntop,modelMask) = -1,
info[ParameterTopGaussian] 		 nb = -1
info[ParameterTopGaussian] 		 model = 
info[info] 	 ------------------------------------------------------ 
info[ParameterDecoder] 	 --dPenalty 	 model penalties = 500.0:0.0, 500.0:0.0, 10.0
info[ParameterDecoder] 	 --dDurationConstraints 	 duration constraints during decoding [none|(minimal|periodic|fixed,value)] = none
info[ParameterDecoder] 	 --dComputeLLhR 	 score is Log Likelihood Ratio = false
info[ParameterDecoder] 	 --dShift 	 size of a step = 1
[FeatureSet] read : compute data RJ22_020710b // % mem free=0.05900044155801672 used=53 max=910
***none=none
***none=add
***none=remplace
show = show
info[info] 	 ====================================================== 
info[program] 	 name = MSeg
info[info] 	 ------------------------------------------------------ 
info[show] 	 [options] show
info[show] 	 show = show
info[ParameterFeature-Input] 	 --fInputMask 	 Features input mask = build/audio/base/RJ22_020710b.wav
info[ParameterFeature-Input] 	 --fInputDesc 	 Features info (type[,s:e:ds:de:dds:dde,dim,c:r:wSize:method]) = audio2sphinx,1:1:0:0:0:0,13,0:0:0:0
info[ParameterFeature-Input] 	 	 type [sphinx,spro4,htk,gztxt,audio2sphinx] = audio2sphinx (4)
info[ParameterFeature-Input] 	 	 static [0=not present,1=present ,3=to be removed] = 1
info[ParameterFeature-Input] 	 	 energy [0,1,3] = 1
info[ParameterFeature-Input] 	 	 delta [0,1,2=computed on the fly,3] = 0
info[ParameterFeature-Input] 	 	 delta energy [0,1,2=computed on the fly,3] = 0
info[ParameterFeature-Input] 	 	 delta delta [0,1,2,3] = 0
info[ParameterFeature-Input] 	 	 delta delta energy [0,1,2,3] = 0
info[ParameterFeature-Input] 	 	 file dim = 13
info[ParameterFeature-Input] 	 	 normalization, center [0,1] = 0
info[ParameterFeature-Input] 	 	 normalization, reduce [0,1] = 0
info[ParameterFeature-Input] 	 	 normalization, window size = 0
info[ParameterFeature-Input] 	 	 normalization, method [0 (segment), 1 (cluster), 2 (sliding), 3 (warping)] =0
info[info] 	 ------------------------------------------------------ 
info[ParameterSegmentationFile-Input] 	 --sInputMask 	 segmentation mask = ./build/diarization/RJ22_020710b/show.i.seg
info[ParameterSegmentationFile-Input ([seg,bck,ctl,saus.seg,seg.xml,media.xml],[ISO-8859-1,UTF8])] 	 --sInputFormat 	 segmentation format = seg,ISO-8859-1
info[ParameterSegmentationFile-Output] 	 --sOutputMask 	 segmentation mask = ./build/diarization/RJ22_020710b/show.s.seg
info[ParameterSegmentationFile-Output ([seg,bck,ctl,saus.seg,seg.xml,media.xml],[ISO-8859-1,UTF8])] 	 --sOutputFormat 	 segmentation format = seg,ISO-8859-1
info[info] 	 ------------------------------------------------------ 
info[ParameterModel] 	 --kind 	 kind of Gaussians [FULL,DIAG] = FULL(0)
info[info] 	 ------------------------------------------------------ 
info[ParameterSegmentation] 	 --sMethod 	 seg similarity [BIC,GLR,KL2,GD,H2] = GLR(1)
info[ParameterSegmentation] 	 --sThr 	 seg threshold = -2.147483648E9
info[ParameterSegmentation] 	 --sModelWindowSize 	 seg 1/2 window size (in features) = 250
info[ParameterSegmentation] 	 --sMinimumWindowSize 	 seg min size segment (in features) = 250
info[ParameterSegmentation] 	 --sRecursion 	 segmentation make by a recursion fonction = false
[FeatureSet] read : compute data RJ22_020710b // % mem free=0.052568086878668145 used=47 max=910
echo "diarization complete"
diarization complete
date +%s%N | cut -b1-13
1488395172725
rm -rf build/audio/segmented/RJ22_020710b
mkdir -p build/audio/segmented/RJ22_020710b
cat build/diarization/RJ22_020710b/show.s.seg | cut -f 3,4,8 -d " " | \
while read LINE ; do \
	start=`echo $LINE | cut -f 1 -d " " | perl -npe '$_=$_/100.0'`; \
	len=`echo $LINE | cut -f 2 -d " " | perl -npe '$_=$_/100.0'`; \
	sp_id=`echo $LINE | cut -f 3 -d " "`; \
	timeformatted=`echo "$start $len" | perl -ne '@t=split(); $start=$t[0]; $len=$t[1]; $end=$start+$len; printf("%08.3f-%08.3f\n", $start,$end);'` ; \
	if [ ${sp_id} == 'A' ]; then \
		sox build/audio/base/RJ22_020710b.wav -c 1  build/audio/segmented/RJ22_020710b/RJ22_020710b_${timeformatted}_${sp_id}.wav trim $start $len remix 1; \
	elif [ ${sp_id} == 'B' ]; then \
		sox build/audio/base/RJ22_020710b.wav -c 1  build/audio/segmented/RJ22_020710b/RJ22_020710b_${timeformatted}_${sp_id}.wav trim $start $len remix 2; \
	else \
		sox build/audio/base/RJ22_020710b.wav --norm build/audio/segmented/RJ22_020710b/RJ22_020710b_${timeformatted}_${sp_id}.wav trim $start $len; \
	fi \
done
sox WARN dither: dither clipped 1 samples; decrease volume?
sox WARN dither: dither clipped 1 samples; decrease volume?
sox WARN dither: dither clipped 1 samples; decrease volume?
sox WARN dither: dither clipped 1 samples; decrease volume?
mkdir -p `dirname build/trans/RJ22_020710b/wav.scp`
/bin/ls build/audio/segmented/RJ22_020710b/*.wav  | \
	perl -npe 'chomp; $orig=$_; s/.*\/(.*)_(\d+\.\d+-\d+\.\d+)_(.*)\.wav/\1-\3---\2/; $_=$_ .  " $orig\n";' | LC_ALL=C sort > build/trans/RJ22_020710b/wav.scp
cat build/trans/RJ22_020710b/wav.scp | perl -npe 's/\s+.*//; s/((.*)---.*)/\1 \2/' > build/trans/RJ22_020710b/utt2spk
utils/utt2spk_to_spk2utt.pl build/trans/RJ22_020710b/utt2spk > build/trans/RJ22_020710b/spk2utt
rm -rf build/trans/RJ22_020710b/fbank
steps/make_fbank.sh --fbank-config conf/fbank.16k.conf --cmd "$train_cmd" --nj 1 \
	build/trans/RJ22_020710b build/trans/RJ22_020710b/exp/make_fbank build/trans/RJ22_020710b/fbank || exit 1
steps/make_fbank.sh --fbank-config conf/fbank.16k.conf --cmd run.pl --nj 1 build/trans/RJ22_020710b build/trans/RJ22_020710b/exp/make_fbank build/trans/RJ22_020710b/fbank
steps/make_fbank.sh: moving build/trans/RJ22_020710b/feats.scp to build/trans/RJ22_020710b/.backup
utils/validate_data_dir.sh: Successfully validated data-directory build/trans/RJ22_020710b
steps/make_fbank.sh: [info]: no segments file exists: assuming wav.scp indexed by utterance.
Succeeded creating filterbank features for RJ22_020710b
steps/compute_cmvn_stats.sh build/trans/RJ22_020710b build/trans/RJ22_020710b/exp/make_fbank build/trans/RJ22_020710b/fbank || exit 1
steps/compute_cmvn_stats.sh build/trans/RJ22_020710b build/trans/RJ22_020710b/exp/make_fbank build/trans/RJ22_020710b/fbank
Succeeded creating CMVN stats for RJ22_020710b
echo "feature generation done"
feature generation done
date +%s%N | cut -b1-13
1488395176992
rm -rf build/trans/RJ22_020710b/eesen && mkdir -p build/trans/RJ22_020710b/eesen
steps/decode_ctc_lat.sh --cmd "$decode_cmd" --nj 1 --beam 17.0 \
--lattice_beam 8.0 --max-active 5000 --skip_scoring true \
--acwt 0.8 ~/eesen/asr_egs/tedlium/v2-30ms/data/lang_phn_test_test_newlm build/trans/RJ22_020710b `dirname build/trans/RJ22_020710b/eesen/decode/log` ~/eesen/asr_egs/tedlium/v2-30ms/exp/train_phn_l5_c320_v1s || exit 1;
steps/decode_ctc_lat.sh --cmd run.pl --nj 1 --beam 17.0 --lattice_beam 8.0 --max-active 5000 --skip_scoring true --acwt 0.8 /home/vagrant/eesen/asr_egs/tedlium/v2-30ms/data/lang_phn_test_test_newlm build/trans/RJ22_020710b build/trans/RJ22_020710b/eesen/decode /home/vagrant/eesen/asr_egs/tedlium/v2-30ms/exp/train_phn_l5_c320_v1s
steps/decode_ctc_lat.sh: feature: norm_vars(true) add_deltas(false)
local/get_ctm_conf.sh `dirname build/trans/RJ22_020710b/eesen` ~/eesen/asr_egs/tedlium/v2-30ms/data/lang_phn_test_test_newlm build/trans/RJ22_020710b/eesen/decode
local/get_ctm_conf.sh build/trans/RJ22_020710b /home/vagrant/eesen/asr_egs/tedlium/v2-30ms/data/lang_phn_test_test_newlm build/trans/RJ22_020710b/eesen/decode
cannot find  build/trans/RJ22_020710b/stm
touch -m build/trans/RJ22_020710b/eesen/decode/.ctm
cat build/trans/RJ22_020710b/eesen/decode/score_8/`dirname RJ22_020710b/eesen`.ctm | perl -npe 's/(.*)-(\w+)---(\S+)/\1_\3_\2/' > build/trans/RJ22_020710b/eesen.segmented.splitw2.ctm
cat build/trans/RJ22_020710b/eesen.segmented.splitw2.ctm > build/trans/RJ22_020710b/eesen.segmented.with-compounds.ctm
cat build/trans/RJ22_020710b/eesen.segmented.with-compounds.ctm > build/trans/RJ22_020710b/eesen.segmented.ctm
cat build/trans/RJ22_020710b/eesen.segmented.ctm | python scripts/segmented-ctm-to-hyp.py > build/trans/RJ22_020710b/eesen.hyp
cat build/trans/RJ22_020710b/eesen.hyp  | perl -npe 'use locale; s/ \(\S+\)/\./; $_= ucfirst();' > build/trans/RJ22_020710b/eesen.txt
mkdir -p `dirname build/output/RJ22_020710b.txt`
cp build/trans/RJ22_020710b/eesen.txt build/output/RJ22_020710b.txt
cat build/trans/RJ22_020710b/eesen.hyp | python scripts/hyp2trs.py > build/trans/RJ22_020710b/eesen.trs
mkdir -p `dirname build/output/RJ22_020710b.trs`
cp build/trans/RJ22_020710b/eesen.trs build/output/RJ22_020710b.trs
echo "final output done"
final output done
date +%s%N | cut -b1-13
1488395318908
cat build/trans/RJ22_020710b/eesen.segmented.ctm | python scripts/unsegment-ctm.py | LC_ALL=C sort -k 1,1 -k 3,3n -k 4,4n > build/trans/RJ22_020710b/eesen.ctm
mkdir -p `dirname build/output/RJ22_020710b.ctm`
cp build/trans/RJ22_020710b/eesen.ctm build/output/RJ22_020710b.ctm
cat build/trans/RJ22_020710b/eesen.hyp | python scripts/hyp2sbv.py > build/trans/RJ22_020710b/eesen.sbv
mkdir -p `dirname build/output/RJ22_020710b.sbv`
cp build/trans/RJ22_020710b/eesen.sbv build/output/RJ22_020710b.sbv
mkdir -p `dirname build/output/RJ22_020710b.srt`
cp build/trans/RJ22_020710b/eesen.ctm build/output/RJ22_020710b.srt
cat build/output/RJ22_020710b.ctm | python scripts/ctm2labels.py > build/output/RJ22_020710b.labels
Finished transcribing, result is in files ./build/output/RJ22_020710b.{txt,trs,ctm,sbv,srt,labels}
```