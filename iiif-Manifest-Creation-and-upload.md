cd /Users/erjhome/RubymineProjects/Amy_Natural_History/splitpdfs.rb
ruby splitpdfs.rb

#configuration (make sure these are the only uncommented commands:
image_directory = '/Users/erjhome/RubymineProjects/Amy_Natural_History/images'
url_prefix = 'http://10.5.96.214:3000' #instance_manifests
manifest_directory = "/Users/erjhome/RubymineProjects/Amy_Natural_History/instance_manifests"
generate_manifests(image_directory, url_prefix, manifest_directory)