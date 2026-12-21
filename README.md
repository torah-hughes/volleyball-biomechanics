# volleyball-biomechanics

Overview

As a volleyball player interested in biomedical engineering, I wanted to see whether ordinary video footage could be used to analyze athletic movement without expensive motion-capture equipment.

This project uses computer vision to estimate knee flexion during a typical three step volleyball approach jump. With further development, this tech could make biomechanical analysis more accessible to athletes and coaches, particularly those without access to specialized equipment.

Methodology

Using Python, OpenCV, and MediaPipe, I explored five athlete tracking methods before implementing a keyframe based approach to estimate knee flexion during takeoff, flight, and landing.

Preliminary Results

41 video frames analyzed

100% left knee measurement completeness

58.54% right knee measurement completeness

4.83degrees mean absolute difference from approximate reference measurements

Limitations & Future Impacts

This preliminary study analyzes a single jump and lacks independent validation. Future development could include more athletes, improved tracking, and wearable sensors to further research landing mechanics and potential injury prevention applications.

Repository

Includes the Python notebook, experimental data, statistical analysis, and visualizations. Original footage is withheld for privacy.
