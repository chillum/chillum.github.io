# frozen_string_literal: true

task default: %i[css main cv]

desc 'main.css, cv.css'
task :css do
  sh 'sass src/main.scss > main.css'
  sh 'sass src/cv.scss > cv/cv.css'
end

desc 'index.html'
task :main do
  sh 'haml src/main.haml > index.html'
end

desc 'cv/index.html'
task :cv do
  sh 'haml src/cv.haml > cv/index.html'
end

desc 'cv.docx'
task :docx do
  sh 'pandoc src/cv.md -o cv.docx'
end
